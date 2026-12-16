---
title: "Using Number Sequence"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Number Sequence

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-number-sequence.mp4" type="video/mp4">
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

### Number markers in the order they play

1. Press ++cmd+1++ to show only Marker Names.
2. Choose [`Number Sequence`](/user-guide/operations/number-sequence/) from the card's menu. `Use original names` is on, so each marker keeps its name and gains a number.
3. In Order, choose Timeline Order.
4. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Plays at | Current Name | New Name |
|----------|--------------|----------|
| `00:00:05:00` | `Beat` | `Beat 01` |
| `00:00:12:00` | `Beat` | `Beat 02` |

!!! info "Info"
    Only the rows this card changes are counted: selected, visible, and matching Applies to and Only when.

## More Examples

### One base name for every row

1. Turn off `Use original names`.
2. In Base name, type `Shot`.
3. In Location, choose Before name.

| Current Name | New Name |
|--------------|----------|
| `Wide` | `01 Shot` |
| `OTS` | `02 Shot` |

### Leave room between numbers

1. Set Starting number to `10`, Step to `10`, and Number of digits to `3`.
2. Choose Separator `Hyphen (-)`.

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide-010` |
| `OTS` | `OTS-020` |
| `CU` | `CU-030` |

### Start again in each project

1. Turn on `Restart for each project`.

| Project | Current Name | New Name |
|---------|--------------|----------|
| Scene_01 | `Wide` | `Wide 01` |
| Scene_01 | `CU` | `CU 02` |
| Scene_02 | `Wide` | `Wide 01` |

### Number only To Do markers

1. Set Only when to `mk:todo`.
2. Choose Separator `Underscore (_)`.

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Task A` | `Task A_01` |
| Chapter marker | `Intro` | `Intro` |
| To Do marker | `Task B` | `Task B_02` |

Rows that do not match take no number, so the count has no gaps.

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
