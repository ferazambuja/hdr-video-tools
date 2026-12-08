# HDR Video Tools

HDR Video Tools is a macOS app for inspecting, measuring, and comparing HDR images and video. It gives colorists, QC teams, and imaging engineers one place to read signal values, check HDR metadata, and measure differences between versions, from a single pixel to an entire sequence.

Apple silicon · macOS 26 or later

[Releases](#releases) · [Features](#features) · [App views](#app-views)

![Night Harbor in HDR Video Tools with RGB Parade, an All RGB histogram, and the full-file scan timeline.](media/hdr-viewer.avif)

This decoded frame from the synthetic Night Harbor clip at **00:03.500** reaches **1,732 nits peak luminance (Y)**, with **71 pixels above 1,000 nits**. The full scan covers **144 frames**.

## Releases

I’m currently developing HDR Video Tools for macOS. Thanks for taking a look! When the first version is ready, you’ll find the download and release notes on [GitHub Releases](https://github.com/ferazambuja/hdr-video-tools/releases).

## Features

### Picture modes and scopes

- **Viewer modes.** HDR Source, False Color, Gamut Classes, Zebra, Histogram Band Mask, and Red, Green, or Blue Channel Solo.
- **Waveforms.** View luminance Y or maxRGB, switch to RGB Parade or RGB Overlay, and zoom into near-black levels. Exposure and mastering guides are available on supported scopes.
- **Histograms.** View Y, maxRGB, All RGB, or individual channels. Lock the count scale or select a band to highlight matching pixels in the image.
- **Scope units.** Scales include nits, luminance stops relative to 203-nit HDR reference white, PQ signal percent, and full- or limited-range 10-bit PQ code equivalents.
- **Chromaticity.** Explore CIE 1931 xy density with Rec.709, P3-D65, BT.2020, and mastering-display outlines when available. See where pixels fall on the gamut map and how many fall outside each gamut.

### Pixel and signal inspection

- **Pixel probes.** Hover over or pin a pixel to read its values, including the original codes when available. Use a pixel grid or select the area you want to measure.
- **Line profiles and bright areas.** Measure a row, column, or line segment with linked cursors. Jump to the brightest pixel or find connected Bright Regions.
- **Paused P010.** Use Native Code Parade to view Y′, Cb, and Cr with nominal and out-of-range counts. Check the vectorscope against 75% and 100% guides and inspect excursions in reconstructed RGB.

### A/B comparison

- **Inputs.** Compare compatible stills, matched paused video frames, or supported reference sequences.
- **Modes.** Switch between Side by Side, Wipe, Blink, and Map. Link pixel positions, pins, selected areas, line profiles, scopes, and compatible diagnostic views across A and B.
- **Difference analysis.** Measure signed luminance differences and ΔEITP. See how differences are distributed, rank regions, and jump to the largest difference.
- **Video ranges.** Use the A/B time rulers to browse matched frames and measure differences over an interval. Open the matching frames from a saved Range Findings report.

### Scan and report

- **Scan a file or interval.** Plot peak and mean values over time, count pixels above a threshold or outside a gamut, and see which frames were measured.
- **Findings.** Find individual frames and sustained events, mark them on the timeline, and return to measured frames. Trace a pixel over time or check for repeated decoded frames in supported videos.
- **Save and export.** Save and reopen findings or resume an interrupted scan. Export JSON measurements, CSV tables, PDF reports, 16-bit RGB PQ frame PNGs, and SDR diagnostic PNGs.

### Media and rendering

- **Media formats.** Open HDR video in MP4, MOV, or MKV and HDR stills in PNG, HEIC, or AVIF, depending on the encoding.
- **Media Information.** Search container and stream metadata, including HDR10 declarations and HDR10+ or Dolby Vision frame metadata when available.
- **Paused Tone Mapping.** Compare the original and tone-mapped previews with linked probes, line profiles, and scopes. See how neutral tones map across luminance levels.

<a name="follow-a-highlight-in-night-harbor"></a>
<a name="gallery"></a>

## App views

### Picture modes and scopes

![False Color with a luminance scale, Gamut Classes with a legend, RGB Parade with an All RGB histogram, and a CIE 1931 xy plot.](media/hdr-scope-panels.avif)

### A/B comparison, native code values, and Findings

![HDR reference and candidate stills above a ΔEITP difference map, a threshold result in Scan Findings, and the 10-bit P010 Native Code Parade.](media/hdr-comparison-panels.avif)

## Roadmap

I’m working on playback across more formats and displays, tools for spotting banding and other artifacts across a clip, and more ways to inspect dynamic HDR metadata.

Developed by **Fernando Voltolini de Azambuja**.
