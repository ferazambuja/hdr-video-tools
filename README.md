# HDR Video Tools

HDR Video Tools is a macOS app for inspecting, measuring, and comparing HDR still images and video. It gives colorists, QC teams, and imaging engineers one place to read signal values, check HDR metadata, and measure differences between versions, from a single pixel to an entire sequence.

In development · Apple silicon · macOS 26 or later

[Releases](#releases) · [Features](#features) · [Roadmap](#image-quality-roadmap) · [App views](#app-views)

[![Night Harbor in HDR Video Tools with RGB Parade, an All RGB histogram, and the full-file scan timeline.](media/hdr-viewer-preview.avif)](media/hdr-viewer.avif "Open the lossless viewer image")

In the decoded Night Harbor frame at **00:03.500**, luminance (Y) peaks at **1,732 nits**, and **71 of 921,600 pixels** are above **1,000 nits**. The full scan of the synthetic clip covers **144 frames**.

## Releases

I’m currently developing HDR Video Tools for macOS. Thanks for taking a look! When the first version is ready, you’ll find the download and release notes on [GitHub Releases](https://github.com/ferazambuja/hdr-video-tools/releases).

## Features

### Picture modes and scopes

- **Viewer modes.** HDR Source, False Color, Gamut Classes, and Zebra. Pause to use Histogram Band Mask or choose Red, Green, or Blue Channel Solo.
- **Waveforms.** View luminance Y or maxRGB, switch to RGB Parade or RGB Overlay, and zoom into near-black levels. Use exposure guides and pause to see declared mastering guides.
- **Histograms.** View Y or maxRGB during playback. Pause for All RGB, individual channels, or a Y or maxRGB band selection. Lock the count scale to compare frames.
- **Scope units.** Read values in nits. For PQ sources, Y scopes also offer stops relative to 203-nit HDR reference white, and RGB and maxRGB scopes offer PQ signal percent and full- or limited-range 10-bit PQ code equivalents.
- **Chromaticity.** Explore CIE 1931 xy density with Rec.709, P3-D65, and BT.2020 outlines. For pixels above your luminance threshold, see how many fall outside Rec.709 or P3-D65. Pause to see the declared mastering-display outline when available.

### Pixel and signal inspection

- **Pixel probes.** Hover over or pin a pixel to read its values, including the original codes when available. Use a pixel grid or select the area you want to measure.
- **Line profiles and bright areas.** On a still image or paused frame, measure a row, column, or line segment with linked cursors. Jump to the brightest pixel or find connected Bright Regions.
- **Paused P010.** Use Native Code Parade to view Y′, Cb, and Cr with nominal and out-of-range counts. Check the vectorscope against 75% and 100% guides and inspect excursions in reconstructed RGB.

### A/B comparison

- **Inputs.** Compare compatible stills, matched paused video frames, or prepared PQ reference sequences.
- **Modes.** Switch between Side by Side, Wipe, Blink, and Map. Link pixel positions, pins, selected areas, line profiles, scopes, and compatible diagnostic views across A and B.
- **Difference analysis.** Measure signed luminance differences and ΔEITP. See how differences are distributed, rank regions, and jump to the largest difference.
- **Video ranges.** Use the A/B time rulers to browse matched frames and measure differences over an interval. Open the matching frames from a saved Range Findings report.

### Scan and report

- **Scan a file or interval.** Plot peak and mean values over time, count pixels above a threshold or outside a gamut, and see which frames were measured.
- **Findings.** Find individual frames and sustained events, mark them on the timeline, and return to measured frames. After a verified scan, trace a pixel over time or check for repeated decoded frames.
- **Save and export.** Save and reopen findings or resume an interrupted scan. Export JSON measurements, CSV tables, PDF reports, 16-bit RGB PQ frame PNGs, and SDR diagnostic PNGs.

### Media and rendering

- **Media formats.** Open limited-range HEVC Main 10 video with PQ and BT.2020 in MP4, MOV, or MKV. Still image formats include 16-bit PQ or HLG PNG, supported PQ HEIC and AVIF, and selected gain-map JPEGs.
- **Media Information.** Search container and stream metadata, including HDR10 declarations, and inspect a paused frame’s HDR10+ or Dolby Vision metadata where available. For Dolby Vision Profile 7 and 8.1 files, picture measurements use the HDR10 base layer.
- **Paused Tone Mapping.** Compare the original and tone-mapped previews with linked probes, line profiles, and scopes. See how neutral tones map across luminance levels.

<a name="roadmap"></a>

## Image quality roadmap

### Up next

- **Clearer scope readouts.** See which channels overlap in the RGB histogram. In the paused Native Code Parade, distinguish an unmeasured frame from one with no out-of-range samples and read stored 10-bit Y′CbCr codes separately from projected luminance.
- **Easier navigation from findings.** See at a glance which action previews a selected picture, marks it on the timeline, or restores the exact frame in the viewer.

### Planned

- **HDR metadata and picture measurements.** Extend the Dolby Vision and HDR10+ scan histories with checks against decoded picture values when the metadata uses the same measurement method and covers the same area and time span.

### In exploration

- **Banding in HDR gradients.** I’m testing whether a banding cue can reliably point to affected regions in still images and paused frames. Early tests sometimes highlighted dither or picture detail.
- **HDR render comparisons.** I’m using matched reference renders to study how selected HDR10+ and Dolby Vision settings affect highlight luminance and color.

<a name="follow-a-highlight-in-night-harbor"></a>
<a name="gallery"></a>

## App views

### Picture modes and scopes

[![False Color with a luminance scale, Gamut Classes with a legend, RGB Parade with an All RGB histogram, and a CIE 1931 xy plot.](media/hdr-scope-panels-preview.avif)](media/hdr-scope-panels.avif "Open the lossless scope images")

### A/B comparison, native code values, and Findings

[![HDR reference and candidate stills above a Delta E ITP difference map, a threshold result in Scan Findings, and the 10-bit P010 Native Code Parade.](media/hdr-comparison-panels-preview.avif)](media/hdr-comparison-panels.avif "Open the lossless comparison images")

Developed by **Fernando Voltolini de Azambuja**.
