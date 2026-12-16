---
title: "Using Prefix"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Prefix

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-prefix.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

<br>

The video shows the whole trip: out of Final Cut Pro, renamed, and back again. To bring your own names in:

1. Open **ReEntry Pro**.
2. Bring in a timeline or a library, in any of these ways:
    - Drag a project or a library out of Final Cut Pro onto the **ReEntry Pro** window.
    - Drop a `.fcpxml` or `.fcpxmld` file onto the window.
    - Choose `File` → `Open XML…` (++cmd+o++).
3. The list shows every item **ReEntry Pro** can rename, all ticked. Untick any row you want to leave alone.

!!! info "Info"
    The file or library you open is never changed. Apply changes the names inside **ReEntry Pro**, and Save or Send always write a new copy.

## Step by Step

### Add a scene number to every clip

1. Press ++cmd+4++ to show only Clips.
2. Choose [`Prefix`](/user-guide/operations/prefix/) from the card's menu.
3. In Prefix, type the text to add, such as `Sc12_`.
4. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Sc12_Wide` |
| `OTS` | `Sc12_OTS` |

!!! info "Info"
    Spaces you type are kept, so `Draft␣` gives `Draft Interview`.

## More Examples

### Put the clip's name in front of each marker

1. Press ++cmd+1++ for Marker Names.
2. In Prefix, press + and choose Clip Name, then type `_`.

| Current Name | Clip | New Name |
|--------------|------|----------|
| `Pickup` | `A001_C004` | `A001_C004_Pickup` |

If a row has no value for a tag, it keeps its name and a grey note such as No Project says why.

### Name multicam angles

1. Press ++cmd+6++ for Multicam.
2. In Prefix, type `Cam␣` (with a space).
3. In Only when, type `kd:angle`, so only the angles change.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Multicam angle | `A` | `Cam A` |
| Multicam clip | `Interview` | `Interview` |

### Flag clips without a scene

1. Choose Applies to `Clips`.
2. In Only when, type `-sc:*` (no Scene).
3. In Prefix, type `NO-SCENE_`.

| Scene | Current Name | New Name |
|-------|--------------|----------|
| *(none)* | `Wide` | `NO-SCENE_Wide` |
| `13A` | `OTS` | `OTS` |

### Different prefixes for chapters and to-dos

1. On the first Prefix card, type `CH – ` and set Only when to `mk:chapter`.
2. Press `Add Operation`, choose Prefix, type `TODO – `, and set Only when to `mk:todo`.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker | `Intro` | `CH – Intro` |
| To Do marker | `Fix gate` | `TODO – Fix gate` |

Cards run from top to bottom, and each one changes only the rows its Only when finds.

## ReEntry Pro to Final Cut Pro

When the New Name column looks right, choose how to keep the names:

| Button | Shortcut | What it does |
|--------|----------|--------------|
| Apply | ++cmd+s++ | Changes the names inside **ReEntry Pro**. Nothing is written yet, and `Edit` → `Undo Rename` takes it back |
| Send to Final Cut Pro | ++option+cmd+s++ | Writes a renamed copy and opens it in Final Cut Pro, which asks which library to import it into |
| Save | ++shift+cmd+s++ | Writes a new `.fcpxmld` or `.fcpxml` file. Bring it into Final Cut Pro with `File` → `Import` → `XML…` |

!!! info "Info"
    Save and Send include the preview, so you can skip Apply. The file you opened is never changed.

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.
