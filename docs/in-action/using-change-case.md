---
title: "Using Change Case"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Change Case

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
  <source src="/assets/rp-in-action-using-change-case.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

A short demo of the basics. The steps below go further.

<hr>

## Step by Step

### Title Case for every clip

1. Press ++cmd+4++ to show only Clips.
2. Choose Change Case from the card's menu.
3. In Case type, choose Title Case.
4. Check the New Name column, then save or send the names, as described in [Save or send](#save-or-send).

| Current Name | New Name |
|--------------|----------|
| `wide shot v2` | `Wide Shot V2` |
| `b-roll` | `B-Roll` |

!!! info "Info"
    Title Case keeps capitals already in a word, so `WIDE SHOT` stays `WIDE SHOT`. See the next example.

<hr>

## More Examples

### Title Case from names in capitals

1. Choose Case type lowercase on the first card.
2. Press Add Operation, choose Change Case, and choose Title Case.

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `BBC INTERVIEW` | `bbc interview` | `Bbc Interview` |

### Every case type

| Case type | Current Name | New Name |
|-----------|--------------|----------|
| UPPERCASE | `wide shot v2` | `WIDE SHOT V2` |
| lowercase | `Wide Shot V2` | `wide shot v2` |
| camelCase | `wide shot v2` | `wideShotV2` |
| snake_case | `wide shot v2` | `wide_shot_v2` |

### snake_case for markers only

1. Choose Applies to Marker Names.
2. Choose Case type snake_case.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker | `Fix COLOUR` | `fix_colour` |
| Clip | `Fix COLOUR` | `Fix COLOUR` |

### English captions in capitals

1. Choose Applies to Captions.
2. Set Only when to `lg:english`.
3. Choose Case type UPPERCASE.

| Language | Current Name | New Name |
|----------|--------------|----------|
| English | `Hello there` | `HELLO THERE` |
| French | `Bonjour` | `Bonjour` |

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

!!! guide "[Change Case](/user-guide/operations/change-case)"

!!! guide "[Operations](/user-guide/operations)"
