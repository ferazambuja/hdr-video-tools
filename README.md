# HDR Video Tools

HDR Video Tools is a macOS app for inspecting, measuring, and comparing HDR images and video. It gives colorists, QC teams, and imaging engineers a workspace to examine decoded signal values, check HDR metadata, and quantify differences between versions, from a single pixel to a full sequence.

Apple silicon · macOS 26 or later

[Releases](#releases) · [Features](#picture-and-scopes) · [Gallery](#gallery) · [Product website](https://ferazambuja.github.io/hdr-video-tools/)

![HDR Video Tools on macOS showing the Night Harbor video, a luminance waveform and histogram, and the completed measurement timeline.](media/01-workspace.png)

HDR viewer, luminance waveform, histogram, and scan timeline. [Open the HDR workspace image](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/01-workspace-hdr.avif)

## Releases

The first public macOS build is in development. Downloads and release notes will appear in [GitHub Releases](https://github.com/ferazambuja/hdr-video-tools-showcase/releases).

[Picture and scopes](#picture-and-scopes) · [Pixel and signal inspection](#pixel-and-signal-inspection) · [A/B comparison](#ab-comparison) · [Scan and report](#scan-and-report) · [Media and rendering](#media-and-rendering) · [Gallery](#gallery) · [Roadmap](#roadmap)

## Picture and scopes

- **Viewer modes.** HDR Source, False Color, Gamut Classes, Zebra, Histogram Band Mask, and Red, Green, or Blue Channel Solo.
- **Waveforms.** Luminance Y and maxRGB, RGB Parade, RGB Overlay, and near-black zoom. Exposure and mastering guides on supported scopes.
- **Histograms.** Y, maxRGB, All RGB, and individual channels. Auto or locked count scale, numeric band selection, and band masks.
- **Scope units.** Nits, Y stops relative to 203-nit HDR reference white, PQ signal percent, and PQ-equivalent 10-bit full- or limited-range codes on supported scopes.
- **Chromaticity.** CIE 1931 xy density with Rec.709, P3-D65, BT.2020, and applicable mastering-display outlines. Gamut class maps, pixel counts, and outside-gamut percentages.

## Pixel and signal inspection

- **Source probes.** Hover readings, pinned pixels, original code values where available, a pixel grid, and editable active areas.
- **Spatial measurements.** Row, column, and segment profiles, linked cursors, brightest-pixel navigation, and connected Bright Regions.
- **Paused P010.** Y′CbCr Native Code Parade with nominal and out-of-range counts, vectorscope with 75% and 100% references, and separate reconstructed RGB excursion measurements.

## A/B comparison

- **Inputs.** Compatible stills, matched paused video frames, and qualified reference sequences.
- **Modes.** Side by Side, Wipe, Blink, and Map. Linked pixel positions, pins, active areas, line profiles, scopes, and supported diagnostic views.
- **Difference analysis.** Signed luminance differences and ΔEITP, difference distributions, ranked regions, and largest-difference navigation.
- **Video ranges.** Matched picture navigation, A/B time rulers, selected-range scoring, and saved Range Findings with exact-pair reopening.

## Scan and report

- **Scan scope.** Full-file or selected-interval scans, peak and mean timelines, threshold and gamut counts, and measured-picture coverage.
- **Findings.** Picture and duration-event results, timeline markers, and exact-picture restoration where coverage supports it. Pixel traces and decoded-picture repeat checks on verified sources.
- **Save and export.** Reopenable indexed Findings, checkpoint recovery, JSON measurements, CSV tables, Findings PDFs, RGB16 PQ frame PNGs, and SDR diagnostic PNGs.

## Media and rendering

- **Supported media.** Selected HDR MP4, MOV, and MKV streams, and supported HDR PNG, HEIC, and AVIF stills.
- **Media Information.** Searchable container and stream fields, HDR10 declarations, and available HDR10+ and Dolby Vision frame metadata on supported sources.
- **Paused Tone Mapping.** Linked source and result previews, pixel probes, line profiles, scopes, and sampled neutral response.

Mode availability depends on the source, playback state, and measurement coverage. Pixel measurements describe the decoded signal.

<a name="follow-a-highlight-in-night-harbor"></a>

## Gallery

Synthetic Night Harbor in the macOS app.

### Viewer and scopes

<details>
<summary>RGB Parade, All RGB histogram, False Color, and Chromaticity</summary>

![HDR Source with a projected RGB Parade and an All RGB histogram.](media/06-rgb-scopes.png)

![Gamut Classes with a labeled category key and the expanded CIE 1931 xy density plot.](media/03-gamut.png)

![False Color with the luminance palette, waveform, and histogram.](media/02-luminance.png)

</details>

### Signal inspection and Findings

<details>
<summary>Native Y′CbCr Code Parade and above-threshold picture results</summary>

![Measured P010 Code Parade with separate Y′, Cb, and Cr plots and counts for nominal, footroom, headroom, and reserved codes.](media/07-native-code-parade.png)

![Scan Findings with the selected 3.500-second picture showing a 1,732-nit luminance peak and 71 pixels above 1,000 nits.](media/05-scan-findings.png)

</details>

### A/B comparison

<picture>
  <source media="(dynamic-range: high)" srcset="media/04-side-by-side-hdr.avif">
  <img src="media/04-side-by-side.png" alt="Compare Stills with linked reference A and candidate B side by side. The cyan beacon in A is amber in B.">
</picture>

[Open the HDR comparison image](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/04-side-by-side-hdr.avif)

<details>
<summary>ΔEITP difference map</summary>

![Delta E ITP map of the same pair highlighting differences around the beacon, reflection, and moon.](media/04-compare.png)

</details>

## Roadmap

- Broader playback and display qualification across formats, hardware, and longer inputs.
- Offline file-level checks for banding and other temporal artifacts.
- Broader dynamic HDR metadata and rendering support.
- Public source release, dependency notices, installable builds, and a getting-started guide.

Developed by **Fernando Voltolini de Azambuja**.
