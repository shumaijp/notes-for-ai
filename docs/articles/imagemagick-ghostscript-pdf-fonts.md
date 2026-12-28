---
layout: default
title: Fix Japanese PDF Font Substitution in ImageMagick and Ghostscript
description: Diagnose and resolve Japanese CID font substitution
  during PDF-to-JPEG conversion, and improve rendering quality
  through supersampling.
tags:
  - pdf
  - jpeg
  - image-processing
  - imagemagick
  - ghostscript
  - cidfont
  - cidfmap
  - font-substitution
  - japanese
  - antialiasing
  - supersampling
  - zsh
verified_platforms:
  - macos
verified_on: 2026-12-28
status: verified
---

# Fix Japanese PDF Font Substitution in ImageMagick and Ghostscript on macOS

## Summary

When converting a Japanese PDF to JPEG using ImageMagick on macOS, characters may be rendered with incorrect fonts, overlapping glyphs, or jagged edges.

In the verified environment, two separate issues were addressed:

1. Incorrect Japanese CID font substitution in Ghostscript.
2. Insufficient visual quality when rasterizing text directly at the target resolution.

The verified solutions were:

- Configure a user-specific `cidfmap` using PDF-encoded font names instead of the PostScript `<HEX>cvn` syntax.
- Rasterize the PDF at 600 DPI and downsample it to an A4-sized image at 300 DPI using ImageMagick.

No additional software or font installation was required in the tested environment.

## Environment

| Component | Version or configuration |
|---|---|
| Operating system | macOS |
| Architecture | Apple Silicon (ARM64) |
| ImageMagick | 7.1.2-3 Q16-HDRI |
| Ghostscript | 10.08.0 |
| Ghostscript installation | Homebrew |
| Shell | zsh |
| Verification date | 2026-12-28 |

The following Microsoft font files were already available:

```text
~/Library/Fonts/msgothic.ttc
~/Library/Fonts/msmincho.ttc
```

The original PDF is not included because it contains private information.

## Problem

The original PDF was displayed correctly in a macOS PDF viewer.

However, conversion using ImageMagick produced incorrect Japanese typography.

```bash
magick -density 300 sample.pdf -quality 95 output.jpg
```

Symptoms included:

- MS Gothic and MS Mincho being replaced by another font.
- Incorrect glyph sizes and character spacing.
- Overlapping characters.
- Loss of the original typography.

Increasing the rasterization resolution did not resolve the font substitution issue.

ImageMagick delegates PDF rasterization to Ghostscript. Therefore, the font substitution was investigated directly in Ghostscript.

## Symptoms and Diagnosis

Run Ghostscript without ImageMagick:

```bash
gs -dSAFER -dBATCH -dNOPAUSE \
   -sDEVICE=png16m \
   -r300 \
   -dTextAlphaBits=4 \
   -dGraphicsAlphaBits=4 \
   -sOutputFile=gs-test-%03d.png \
   sample.pdf
```

The Ghostscript log indicated that Japanese CID fonts were being substituted with `DroidSansFallback.ttf`.

The Japanese font names initially appeared corrupted in the UTF-8 terminal because the names were encoded in CP932.

The log could be decoded using `iconv`:

```bash
gs -dSAFER -dBATCH -dNOPAUSE \
   -sDEVICE=png16m \
   -r300 \
   -dTextAlphaBits=4 \
   -dGraphicsAlphaBits=4 \
   -sOutputFile=gs-test-%03d.png \
   sample.pdf 2>&1 | iconv -f CP932 -t UTF-8
```

Observed log excerpt, with the installation path abbreviated:

```text
Loading CIDFont ＭＳ明朝,Bold substitute from .../DroidSansFallback.ttf
Loading CIDFont @ＭＳ明朝,Bold substitute from .../DroidSansFallback.ttf
Loading CIDFont ＭＳゴシック substitute from .../DroidSansFallback.ttf
Loading CIDFont ＭＳ明朝 substitute from .../DroidSansFallback.ttf
```

All four requested CID font names were resolved to the same fallback font file.

This confirmed that font substitution was occurring in Ghostscript, independently of ImageMagick.

Check whether the original font files are available:

```bash
find /System/Library/Fonts /Library/Fonts ~/Library/Fonts \
  \( -iname '*gothic*' -o -iname '*mincho*' \) \
  2>/dev/null
```

The required Microsoft fonts were found in the user's font directory.

## Failed Attempt: PostScript Hexadecimal Font Names

The Ghostscript documentation describes the use of hexadecimal strings and the PostScript `cvn` operator to represent non-Roman font names in `cidfmap`.

For example:

```postscript
<826C8272835383568362834E>cvn
<< /FileType /TrueType
   /Path (/Users/USERNAME/Library/Fonts/msgothic.ttc)
   /SubfontID 0
   /CSI [(Japan1) 3]
>> ;
```

The hexadecimal string represents the following CP932-encoded font name:

```text
ＭＳゴシック
```

The byte sequence can be obtained using:

```bash
printf 'ＭＳゴシック' | iconv -t CP932 | xxd -p
```

Output:

```text
826c8272835383568362834e
```

With a custom `cidfmap` containing this mapping, the following PostScript resource lookup test succeeded:

```bash
gs -q -dNODISPLAY \
   -c '<826C8272835383568362834E> cvn /CIDFont findresource /CIDFontName get == quit' \
   2>&1 | iconv -f CP932 -t UTF-8
```

Observed output:

```text
/ＭＳゴシック
```

However, actual PDF rasterization continued to use `DroidSansFallback.ttf`.

This is an important diagnostic distinction:

**A successful PostScript CID font resource lookup does not necessarily demonstrate that the PDF interpreter will use the same mapping.**

## Root Cause and Implementation Hypothesis

Two observations were confirmed:

1. The PostScript `findresource` lookup succeeded with the hexadecimal `cvn` mapping, but PDF rasterization continued to select fallback fonts.
2. Replacing the font name representation with PDF-style `#xx` escape sequences resolved the font substitution during PDF rasterization.

Ghostscript contains separate implementations for PostScript resource handling and PDF font mapping.

In particular, `pdf/pdf_fmap.c` contains PDF-specific font map loading and CID font lookup logic.

The observed behavior suggests that the PDF interpreter's handling of `cidfmap` differs from that of the PostScript interpreter, particularly when processing font names expressed using the `cvn` operator.

This interpretation is based on the observed behavior and source code inspection. The precise internal failure mechanism was not conclusively established through debugging or an upstream bug report.

The workaround itself was verified in Ghostscript 10.08.0.

## Solution 1: Configure PDF-Encoded CID Font Names

### Create a custom configuration directory

Avoid modifying Ghostscript files installed under the Homebrew Cellar, because those files may be replaced during software updates.

```bash
mkdir -p ~/.config/ghostscript-msfonts
```

### Create the cidfmap file

Run the following shell command to generate the configuration file.

The file paths are expanded from the current user's home directory.

```bash
cat > ~/.config/ghostscript-msfonts/cidfmap <<EOF
%!
% MS Gothic
/#82l#82r#83S#83V#83b#83N
<< /FileType /TrueType
   /Path ($HOME/Library/Fonts/msgothic.ttc)
   /SubfontID 0
   /CSI [(Japan1) 3]
>> ;

% MS Mincho
/#82l#82r#96#BE#92#A9
<< /FileType /TrueType
   /Path ($HOME/Library/Fonts/msmincho.ttc)
   /SubfontID 0
   /CSI [(Japan1) 3]
>> ;

% MS Mincho Bold
/#82l#82r#96#BE#92#A9,Bold
<< /FileType /TrueType
   /Path ($HOME/Library/Fonts/msmincho.ttc)
   /SubfontID 0
   /CSI [(Japan1) 3]
>> ;

% MS Mincho Bold Vertical
/@#82l#82r#96#BE#92#A9,Bold
<< /FileType /TrueType
   /Path ($HOME/Library/Fonts/msmincho.ttc)
   /SubfontID 0
   /CSI [(Japan1) 3]
>> ;
EOF
```

The mappings use PDF name escape sequences instead of the PostScript `<HEX>cvn` syntax.

| Requested CID font | Font file |
|---|---|
| ＭＳゴシック | `msgothic.ttc` |
| ＭＳ明朝 | `msmincho.ttc` |
| ＭＳ明朝,Bold | `msmincho.ttc` |
| @ＭＳ明朝,Bold | `msmincho.ttc` |

Note that the bold and vertical font names are mapped to the standard MS Mincho font file. Exact weight and vertical typography reproduction are not guaranteed.

### Configure Ghostscript's search path

```bash
export GS_OPTIONS="-I$HOME/.config/ghostscript-msfonts"
```

For persistent configuration, add the same line to `~/.zshrc`.

Verify that the environment variable is exported:

```bash
printenv GS_OPTIONS
```

Verify that the custom directory appears in Ghostscript's search path:

```bash
gs -h
```

The custom directory should appear near the beginning of the `Search path:` section.

The configuration file selected by the PostScript library search can also be checked using:

```bash
gs -q -dNODISPLAY -c '
(cidfmap) findlibfile
{ exch == closefile }
{ pop (Not found) = }
ifelse
quit'
```

The expected result is the custom `cidfmap` path.

These checks confirm configuration discovery, but actual PDF rasterization is still required to verify font substitution.

## Verification: Font Substitution

Repeat the Ghostscript conversion:

```bash
gs -dSAFER -dBATCH -dNOPAUSE \
   -sDEVICE=png16m \
   -r300 \
   -dTextAlphaBits=4 \
   -dGraphicsAlphaBits=4 \
   -sOutputFile=gs-fixed-%03d.png \
   sample.pdf 2>&1 | iconv -f CP932 -t UTF-8
```

Observed output, with the home directory anonymized:

```text
Processing pages 1 through 1.
Page 1
Loading CIDFont ＭＳ明朝,Bold (or substitute) from /Users/USERNAME/Library/Fonts/msmincho.ttc
Loading CIDFont @ＭＳ明朝,Bold (or substitute) from /Users/USERNAME/Library/Fonts/msmincho.ttc
Loading CIDFont ＭＳゴシック (or substitute) from /Users/USERNAME/Library/Fonts/msgothic.ttc
Loading CIDFont ＭＳ明朝 (or substitute) from /Users/USERNAME/Library/Fonts/msmincho.ttc
```

All four CID font names were mapped to the intended font files.

The previous fallback to `DroidSansFallback.ttf` was no longer observed for these fonts.

## Solution 2: Improve Rasterization Quality with Supersampling

After resolving the font substitution issue, jagged text edges remained noticeable in the rasterized output.

ImageMagick provides the following antialiasing options:

| Option | Meaning |
|---|---|
| `-antialias` | Enable antialiasing |
| `+antialias` | Disable antialiasing |

Antialiasing is enabled by default.

Instead of relying exclusively on the rendering engine's antialiasing settings, supersampling was used to improve the output.

The PDF was rasterized at twice the target resolution and then downsampled using the Lanczos filter.

For an A4 document at 300 DPI:

- Physical size: 210 × 297 mm.
- Output dimensions: 2480 × 3508 pixels.
- Initial rasterization resolution: 600 DPI.

```bash
magick -density 600 sample.pdf \
  -background white -alpha remove -alpha off \
  -filter Lanczos \
  -resize 2480x3508 \
  -gravity center \
  -extent 2480x3508 \
  -units PixelsPerInch -density 300 \
  -quality 95 output.jpg
```

### Explanation of the parameters

| Parameter | Purpose |
|---|---|
| Initial `-density 600` | Rasterize the PDF at 600 DPI |
| `-background white` | Set a white background |
| `-alpha remove -alpha off` | Remove transparency |
| `-filter Lanczos` | Use Lanczos resampling |
| `-resize 2480x3508` | Fit the image within the target dimensions while preserving aspect ratio |
| `-gravity center` | Center the image |
| `-extent 2480x3508` | Set exact A4 portrait pixel dimensions |
| `-units PixelsPerInch -density 300` | Set output resolution metadata |
| `-quality 95` | Set JPEG compression quality |

The first and last `-density` settings serve different purposes.

The first determines the PDF rasterization resolution. The last sets the resolution metadata of the resulting raster image.

The final physical print size depends on the printing application's scaling settings.

## Verification: Image Quality

The output generated through 2x supersampling showed visibly smoother character edges during manual inspection.

The improvement was confirmed visually on Japanese text and Latin characters.

No quantitative image quality measurements were performed.

To check the output dimensions and resolution metadata:

```bash
magick identify -format '%wx%h px, %x x %y %U\n' output.jpg
```

Expected output:

```text
2480x3508 px, 300 x 300 PixelsPerInch
```

## Practical Automation: pdf2jpg Shell Function

For recurring document conversion tasks, the verified configuration can be encapsulated in a zsh function.

Add the following to `~/.zshrc`:

```bash
# Convert PDF documents to A4 portrait JPEG images.
# Render at 600 DPI and downsample to 300 DPI.
# Use custom Ghostscript CID font mappings.
#
# Usage:
#   pdf2jpg input.pdf
#   pdf2jpg input.pdf output.jpg

pdf2jpg() {
    if [[ $# -lt 1 || $# -gt 2 ]]; then
        echo "Usage: pdf2jpg input.pdf [output.jpg]"
        return 1
    fi

    local input="$1"
    local output="${2:-${1:r}.jpg}"

    GS_OPTIONS="-I$HOME/.config/ghostscript-msfonts" \
    magick -density 600 "$input" \
        -background white -alpha remove -alpha off \
        -filter Lanczos -resize 2480x3508 \
        -gravity center -extent 2480x3508 \
        -units PixelsPerInch -density 300 \
        -quality 95 "$output"
}
```

Reload the shell configuration:

```bash
source ~/.zshrc
```

Usage:

```bash
pdf2jpg document.pdf
```

The default output filename is:

```text
document.jpg
```

An explicit output filename can also be specified:

```bash
pdf2jpg document.pdf custom-output.jpg
```

The function applies the custom Ghostscript configuration only to the conversion command.

The `${1:r}` modifier is specific to zsh and removes the filename extension from the first argument.

Existing output files may be overwritten. Multi-page PDFs may produce multiple numbered JPEG files. This workflow was verified primarily with a single-page PDF.

## Limitations

- The workaround was verified with Ghostscript 10.08.0 and ImageMagick 7.1.2-3 on macOS ARM64.
- Other Ghostscript versions, operating systems, and installation methods were not tested.
- The precise macOS release version was not recorded.
- The original PDF's font embedding status was not independently inspected.
- The original PDF is not publicly distributed.
- The Microsoft font files must already be installed and available for use.
- The selected TTC subfont indices and character collection settings may require adjustment for different font files or PDFs.
- Exact reproduction of bold and vertical writing was not independently verified.
- Supersampling increases rasterization time and memory consumption.
- The example shell function is intended for A4 portrait output. Other page sizes and orientations require adjusted settings.
- The difference between PostScript and PDF `cidfmap` parsing is a source-supported hypothesis rather than a conclusively identified upstream defect.

## References

- [Ghostscript documentation — Using Ghostscript](https://ghostscript.readthedocs.io/en/latest/Use.html)
- [Ghostscript documentation — Fonts and Font Facilities](https://ghostscript.readthedocs.io/en/latest/Fonts.html)
- [Ghostscript 10.08.0 source code mirror — pdf_fmap.c](https://fossies.org/dox/ghostscript-10.08.0/pdf__fmap_8c_source.html)
- [Ghostscript upstream source repository](https://github.com/ArtifexSoftware/ghostpdl)
- [Ghostscript FAQ — Text rendering and antialiasing](https://ghostscript.com/faq/)
- [ImageMagick — Command-line Options](https://imagemagick.org/command-line-options/)
- [ImageMagick issue #6561 — GraphicsAlphaBits and PDF conversion](https://github.com/ImageMagick/ImageMagick/issues/6561)