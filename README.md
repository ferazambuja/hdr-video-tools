# HDR Video Tools

**Inspect HDR video and still images on macOS.**

Where does a grade push the highlights? Which parts of a frame exceed the target gamut? What changed between a reference and a new version? HDR Video Tools gives colorists, finishing artists, and imaging engineers a way to find the relevant frame, measure the affected pixels, and share the result.

**Apple silicon · macOS 26 or later · Development preview · No download yet**

[Current tools](#what-you-can-inspect) · [Night Harbor walkthrough](#follow-a-highlight-in-night-harbor) · [Roadmap](#roadmap)

<picture>
  <source media="(dynamic-range: high)" srcset="media/01-workspace-hdr.avif">
  <img src="media/01-workspace.png" alt="Night Harbor paused at 3.5 seconds in HDR Video Tools, with a luminance waveform, histogram, and measured timeline.">
</picture>

[Open the HDR workspace image](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/01-workspace-hdr.avif) on a compatible browser and display.

## What you can inspect

| Tool | What it helps you decide |
| --- | --- |
| **Luminance and color** | Read the luminance waveform and histogram. Use false color or zebra to locate highlights. Check Rec.709, P3-D65, and BT.2020 boundaries in an enlarged chromaticity plot and see where each gamut class appears in the picture. |
| **Pixels and regions** | Sample or pin source pixels to revisit their readings as you step through a video. Restrict measurements to an active area or use line profiles to inspect a highlight edge or gradient. |
| **A/B comparison** | Compare compatible stills or matched video frames. Link pixel readings and an area across A and B. Use Side by Side, Wipe, Blink, or a difference map, then inspect the distribution or spatial extent of a change. |
| **File and interval scans** | Measure a whole file or a selected interval. Review the timeline and Scan Findings, return to specific measured frames when coverage supports it, and save indexed findings, CSV, or a PDF for review. |
| **Metadata and rendering** | Inspect HDR declarations and available frame metadata on supported sources. Compare selected tone-mapping settings on a paused picture. |

Pixel measurements describe the decoded file. The brightness you see also depends on the display and viewing setup.

## Follow a highlight in Night Harbor

A grade changes a beacon and its reflection. The six-second synthetic **Night Harbor** scene shows how to locate the flare, see what drives the measurement, and compare versions.

### 1. Find the frame

Generate a full-file scan. The timeline follows peak and mean luminance across all 144 pictures. In **Scan Findings → Pictures**, the 1,000-nit luminance rule finds 13 matching pictures. The brightest peak is **1,732 nits at 3.500 s**. Select that row and use **Restore Measured Picture** to return to it.

![Scan Findings highlights the 3.500-second picture. The row shows a 1,732-nit peak and 71 pixels above the 1,000-nit threshold.](media/05-scan-findings.png)

### 2. Locate the highlight

At 3.500 s, **71 of 921,600 pixels** exceed the threshold. False color shows the small beacon core and its surrounding glow. Use Gamut Classes and Chromaticity to see where saturated colors fall.

<details>
<summary>See the luminance and gamut views</summary>

![False-color view of the beacon flare with a luminance legend, waveform, and histogram.](media/02-luminance.png)

Earlier gamut capture showing color categories in the picture beside the CIE 1931 xy plot.

![Diagnostic colors mark gamut classes in Night Harbor. Reference gamut boundaries appear in the chromaticity plot.](media/03-gamut.png)

</details>

### 3. Compare the versions

Open the synthetic reference and candidate as stills and link matching pixels. The cyan beacon and reflection in A turn amber in B, and the moon highlight changes. Use the difference map to see where the versions diverge.

<picture>
  <source media="(dynamic-range: high)" srcset="media/04-side-by-side-hdr.avif">
  <img src="media/04-side-by-side.png" alt="Night Harbor reference A has a cyan beacon and reflection. Candidate B has an amber beacon and reflection. Both appear in the Compare Stills window.">
</picture>

[Open the HDR comparison image](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/04-side-by-side-hdr.avif) on a compatible browser and display.

<details>
<summary>See the difference map</summary>

Signed luminance differences show what got brighter or darker. A ΔEITP map locates HDR color differences in compatible pairs. The example below uses a fixed display scale. The summary reports measured differences beyond the legend’s upper limit.

![Delta E ITP map for the same Night Harbor pair, with the strongest color changes around the beacon, reflection, and moon.](media/04-compare.png)

</details>

Night Harbor is synthetic. The workspace and comparison images have HDR AVIF and SDR PNG versions. The diagnostic views and Scan Findings image are in SDR.

## Roadmap

- **Playback and display qualification.** Extend timing and HDR presentation checks to more formats, displays, and longer clips.
- **File-level quality checks.** Explore offline checks for banding and temporal artifacts, with evidence that lets a reviewer return to the affected pictures.
- **HDR interpretation and rendering.** Broaden frame and scene metadata support and qualify more rendering comparisons.
- **Public release.** Prepare the source, dependency notices, installable builds, and a getting-started guide.

Developed by **Fernando Voltolini de Azambuja**.
