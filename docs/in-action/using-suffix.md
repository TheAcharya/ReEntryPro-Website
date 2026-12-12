---
title: "Using Suffix"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Suffix

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Basic Setup

1. Open **ReEntry Pro**.
2. Bring in a timeline or a library, in any of these ways:
    - Drag a project or a library out of Final Cut Pro onto the **ReEntry Pro** window.
    - Drop a `.fcpxml` or `.fcpxmld` file onto the window.
    - Choose File › Open XML… (++cmd+o++).
3. The list shows every item **ReEntry Pro** can rename, all ticked. Untick any row you want to leave alone.

!!! info "Info"
    The file or library you open is never changed. Apply changes the names inside **ReEntry Pro**, and Save or Send always write a new copy.

## Demo

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-suffix.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

A short demo of the basics. The steps below go further.

<hr>

## Step by Step

### Add the event to every project

1. Bring in a library, so the projects come with their event.
2. Press ++cmd+3++ to show only Projects.
3. Choose Suffix from the card's menu.
4. In Suffix, type `-`, then press + and choose Event.
5. Check the New Name column, then save or send the names, as described in [Save or send](#save-or-send).

| Current Name | Event | New Name |
|--------------|-------|----------|
| `Edit_V1` | `Day 01` | `Edit_V1-Day 01` |
| `Edit_V2` | `Day 01` | `Edit_V2-Day 01` |

!!! info "Info"
    A project dragged out of Final Cut Pro on its own often has no event in the file, so its rows show No Event. Export the library, or drag it in, to include the event.

<hr>

## More Examples

### A fixed version number

1. In Suffix, type `_v2`.

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide_v2` |

### Stamp each marker with its timecode

1. Press ++cmd+1++ for Marker Names.
2. In Suffix, type `␣@`, then press + and choose Timecode.

| Current Name | Timecode | New Name |
|--------------|----------|----------|
| `Reaction` | `01:02:15:08` | `Reaction @01:02:15:08` |

### Mark sound effects

1. Choose Applies to Clips.
2. In Only when, type `kd:audio`.
3. In Suffix, type `_SFX`.

| Media | Current Name | New Name |
|-------|--------------|----------|
| Audio only | `Door slam` | `Door slam_SFX` |
| Video with audio | `Wide` | `Wide` |

### Tick off to-dos and complete them

1. On the Suffix card, type `␣✓` and set Only when to `mk:todo`.
2. Press Add Operation, choose Marker Type, and set From To Do and To Completed.

| Type | Current Name | New Name |
|------|--------------|----------|
| To Do | `Fix colour` | `Fix colour ✓` · To Do → Completed |
| Chapter | `Part 1` | `Part 1` |

One Apply changes both the name and the marker type.

<hr>

## Save or Send

When the New Name column looks right, choose how to keep the names:

| Button | Shortcut | What it does |
|--------|----------|--------------|
| Apply | ++cmd+s++ | Changes the names inside **ReEntry Pro**. Nothing is written yet, and Edit › Undo Rename takes it back |
| Send to Final Cut Pro | ++option+cmd+s++ | Writes a renamed copy and opens it in Final Cut Pro, which asks which library to import it into |
| Save | ++shift+cmd+s++ | Writes a new `.fcpxmld` or `.fcpxml` file |

!!! info "Info"
    Save and Send include the preview, so you can skip Apply. Final Cut Pro imports the renamed copy beside the original; the original is never changed.

!!! guide "[Suffix](/user-guide/operations/suffix)"

!!! guide "[Operations](/user-guide/operations)"
