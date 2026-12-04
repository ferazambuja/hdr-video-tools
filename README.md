# HDR Video Tools

Inspect what’s in an HDR file. HDR Video Tools is a macOS app in development for examining HDR video and still images, comparing versions, and finding the frames and regions worth a closer look.

**Development preview** · Apple silicon · macOS 26 or later

<picture>
  <source media="(dynamic-range: high)" srcset="media/01-workspace-hdr.avif">
  <img src="media/01-workspace.png" alt="HDR Video Tools showing Night Harbor at the beacon flare, with a waveform, histogram, and measurement timeline">
</picture>

[Open the HDR screenshot](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/01-workspace-hdr.avif) on a compatible browser and display.

## A closer look at Night Harbor

### Find a bright moment

Night Harbor opens dim, then the sky brightens and a brief beacon flare peaks at 3.5 seconds. Scan a file or a selected interval and jump to a measured frame. The waveform and histogram show how light is distributed. False color shows where it is in the picture.

![False-color luminance view of the Night Harbor scene with a nit legend](media/02-luminance.png)

### Inspect the color

See where colors fall relative to Rec.709, P3-D65, and BT.2020. The chromaticity plot shows the distribution, and the gamut-class map shows where those pixels appear in the frame. Inspect individual pixels or limit the analysis to a region.

![Gamut-class view and CIE 1931 xy chromaticity plot with Rec.709, P3-D65, and BT.2020 outlines](media/03-gamut.png)

### Compare two versions

Reference A is on the left and candidate B is on the right. Link matching pixels to inspect the same location in both. Wipe and Blink make small changes easier to spot.

<picture>
  <source media="(dynamic-range: high)" srcset="media/04-side-by-side-hdr.avif">
  <img src="media/04-side-by-side.png" alt="Night Harbor reference A and candidate B shown side by side in Compare Stills">
</picture>

[Open the HDR comparison](https://raw.githubusercontent.com/ferazambuja/hdr-video-tools-showcase/main/media/04-side-by-side-hdr.avif) on a compatible browser and display.

<details>
<summary>See the difference map</summary>

Signed luminance differences show what got brighter or darker. A ΔEITP map locates HDR color differences in compatible pairs.

![Separate ΔEITP color-difference map for the same Night Harbor reference and candidate](media/04-compare.png)

</details>

These screenshots show the development app using a synthetic scene created for this preview. The workspace and side-by-side comparison have HDR and SDR versions. The diagnostic maps are shown in SDR.

## What’s next

- Refine the viewer, scopes, and comparison interface.
- Expand interval-based comparison and investigate tools for finding artifacts such as banding.
- Prepare the source and distribution materials for a future open-source release.

This repository is the public preview. Source code and downloads will accompany a future release.
