# HDR Video Tools

HDR Video Tools is a macOS app for inspecting, measuring, and comparing HDR images and video. It gives colorists, QC teams, and imaging engineers a workspace to examine decoded signal values, check HDR metadata, and quantify differences between versions, from a single pixel to a full sequence.

Apple silicon · macOS 26 or later

[Releases](#releases) · [Features](#features) · [App views](#app-views)

![Night Harbor in HDR Video Tools with RGB Parade, an All RGB histogram, and the full-file scan timeline.](media/hdr-viewer.avif)

**1,732 nits peak luminance Y** · **71 pixels above 1,000 nits** · **144 pictures scanned**

Night Harbor at **00:03.500**. The viewer capture includes the matching HDR source picture. Peak and threshold readings describe the decoded signal.

## Releases

The first public macOS build is in development. Downloads and release notes will appear in [GitHub Releases](https://github.com/ferazambuja/hdr-video-tools-showcase/releases).

## Features

### Picture modes and scopes

- **Viewer modes.** HDR Source, False Color, Gamut Classes, Zebra, Histogram Band Mask, and Red, Green, or Blue Channel Solo.
- **Waveforms.** Luminance Y and maxRGB, RGB Parade, RGB Overlay, and near-black zoom. Exposure and mastering guides on supported scopes.
- **Histograms.** Y, maxRGB, All RGB, and individual channels. Auto or locked count scale, numeric band selection, and band masks.
- **Scope units.** Nits, Y stops relative to 203-nit HDR reference white, PQ signal percent, and PQ-equivalent 10-bit full- or limited-range codes on supported scopes.
- **Chromaticity.** CIE 1931 xy density with Rec.709, P3-D65, BT.2020, and applicable mastering-display outlines. Gamut class maps, pixel counts, and outside-gamut percentages.

### Pixel and signal inspection

- **Source probes.** Hover readings, pinned pixels, original code values where available, a pixel grid, and editable active areas.
- **Spatial measurements.** Row, column, and segment profiles, linked cursors, brightest-pixel navigation, and connected Bright Regions.
- **Paused P010.** Y′CbCr Native Code Parade with nominal and out-of-range counts, vectorscope with 75% and 100% references, and separate reconstructed RGB excursion measurements.

### A/B comparison

- **Inputs.** Compatible stills, matched paused video frames, and qualified reference sequences.
- **Modes.** Side by Side, Wipe, Blink, and Map. Linked pixel positions, pins, active areas, line profiles, scopes, and supported diagnostic views.
- **Difference analysis.** Signed luminance differences and ΔEITP, difference distributions, ranked regions, and largest-difference navigation.
- **Video ranges.** Matched picture navigation, A/B time rulers, selected-range scoring, and saved Range Findings with exact-pair reopening.

### Scan and report

- **Scan scope.** Full-file or selected-interval scans, peak and mean timelines, threshold and gamut counts, and measured-picture coverage.
- **Findings.** Picture and duration-event results, timeline markers, and exact-picture restoration where coverage supports it. Pixel traces and decoded-picture repeat checks on verified sources.
- **Save and export.** Reopenable indexed Findings, checkpoint recovery, JSON measurements, CSV tables, Findings PDFs, RGB16 PQ frame PNGs, and SDR diagnostic PNGs.

### Media and rendering

- **Supported media.** Selected HDR MP4, MOV, and MKV streams, and supported HDR PNG, HEIC, and AVIF stills.
- **Media Information.** Searchable container and stream fields, HDR10 declarations, and available HDR10+ and Dolby Vision frame metadata on supported sources.
- **Paused Tone Mapping.** Linked source and result previews, pixel probes, line profiles, scopes, and sampled neutral response.

Mode availability depends on the source, playback state, and measurement coverage. Pixel measurements describe the decoded signal.

<a name="follow-a-highlight-in-night-harbor"></a>
<a name="gallery"></a>

## App views

### Picture modes and scopes

![Four cropped app panels show False Color with its nit scale, Gamut Classes with its legend, RGB Parade with an All RGB histogram, and CIE 1931 xy density.](media/hdr-scope-panels.avif)

### A/B comparison, native code values, and Findings

![Two HDR reference and candidate stills above the app’s Delta E ITP difference map, the selected threshold result in Scan Findings, and the 10-bit P010 Y′, Cb, and Cr Code Parade.](media/hdr-comparison-panels.avif)

The synthetic Night Harbor images illustrate the same features with and without overlays. Diagnostic plots and palette keys use reference white within the HDR images.

## Roadmap

- Broader playback and display qualification across formats, hardware, and longer inputs.
- Offline file-level checks for banding and other temporal artifacts.
- Broader dynamic HDR metadata and rendering support.
- Public source release, dependency notices, installable builds, and a getting-started guide.

Developed by **Fernando Voltolini de Azambuja**.
