---
title: "Using Regular Expression"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Regular Expression

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Basic Setup

1. [Create Your Configuration](/user-guide/configurations/#add-configuration).
2. Select your desired Export Destination by clicking on the [Folder Icon](/user-guide/general/#export-folder).
3. Duplicate the [Shot Data Notion Template](/user-guide/databases/#notion-template), then create your [Database Profile](/user-guide/databases). Click `Test Connection` before you save.
4. Under [File](/user-guide/general/#extraction-format), set Extraction Format to that Database Profile.
5. Set [Scene Number](/user-guide/general/#scene-number) and [Folder Format](/user-guide/general/#folder-format) under [File](/user-guide/general).
6. Return to Configurations to [Update Active Configuration](/user-guide/configurations/#update-active-configuration).

!!! info "Info"
    This walkthrough extracts and uploads in one run. The app default is `Notion (No Upload)`, which writes a local Notion JSON manifest and PNGs only. `CSV` extracts are local only and do not appear in [Notion Queue](/user-guide/notion-queue). To extract first and upload later, see [Notion Queue](/in-action/notion-queue). Extraction begins as soon as a valid timeline is received.

## Final Cut Pro to Shot List

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-regular-expression.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

<br>

1. Drag and drop your `.fcpxml` or `.fcpxmld` file onto [Extract](/user-guide/extract), or drag a timeline / compound clip from Final Cut Pro.
2. **Shot Data** will begin the extraction. If it cannot open the source stills, `Choose Media Folder` will appear — see [Choose Media Folder](/user-guide/extract#choose-media-folder).
3. Extract runs to completion, then upload shows `Upload (n/total)`.
4. **Shot Data** will write one PNG per shot and a Notion manifest into a uniquely named folder in your Export Destination, then upload that shot list to Notion.
5. When the run finishes, press `Open Notion Database` to view the uploaded shot list, and `Show in Finder` to review the PNGs and manifest.

!!! info "Info"
    `Open Notion Database` appears after extract-and-upload. It is not shown for `Notion (No Upload)` or CSV. Option-click to open the database in your web browser.

<br>

## Afterthoughts

Sample Text
