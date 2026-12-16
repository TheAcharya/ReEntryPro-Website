---
title: "Using Trim"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Trim

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-trim.mp4" type="video/mp4">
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

### Cut captions at a character

1. Press ++cmd+8++ to show only Captions.
2. Choose [`Trim`](/user-guide/operations/trim/) from the card's menu. Trim type starts on `Crop`.
3. In Text, type the character to cut at, such as `#`.
4. Leave Position on Before, so the `#` and everything after it are removed.
5. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | New Name |
|--------------|----------|
| `Subtitle #1` | `Subtitle ` |
| `Subtitle #2` | `Subtitle ` |

!!! info "Info"
    Crop cuts at the first match only, and keeps the space in front of it. Add a second Trim card set to Spaces to tidy the end.

## More Examples

### Keep everything up to a character

1. Choose Trim type `Crop`.
2. Set Text to `_` and Position to `After`.

| Current Name | New Name |
|--------------|----------|
| `Take_FINAL_v2` | `Take_` |

### Tidy spaces

1. Choose Trim type `Spaces`.
2. Leave Position on Both to tidy the ends, or choose All to remove every space.

| Position | Current Name | New Name |
|----------|--------------|----------|
| Both | `␣␣Wide Shot␣␣` | `Wide Shot` |
| All | `␣␣Wide Shot␣␣` | `WideShot` |

`␣` marks a space.

### Remove characters by position

1. Choose Trim type `Character Range`.
2. Set From and To. Positive numbers count from the start (`1` is the first character), negative from the end (`-1` is the last).

| From, To | Current Name | New Name |
|----------|--------------|----------|
| `1`, `1` | `Subtitle #1` | `ubtitle #1` |
| `1`, `3` | `XX_Wide_YY` | `Wide_YY` |
| `-2`, `-1` | `ABCDEF` | `ABCD` |

### Remove a number of characters from the ends

1. Choose Trim type `First & Last Character`.
2. Set Count, and choose First, Last, or Both.

| Count, Position | Current Name | New Name |
|-----------------|--------------|----------|
| `2`, First | `xxWideShotyy` | `WideShotyy` |
| `2`, Both | `xxWideShotyy` | `WideShot` |

### Remove characters you choose

1. Choose Trim type `Custom Characters`.
2. In Custom Characters, type the characters, such as `_-`.
3. Choose Both for the ends, or All for everywhere.

| Position | Current Name | New Name |
|----------|--------------|----------|
| Both | `__Wide__Shot__` | `Wide__Shot` |
| All | `A_B-C__D` | `ABCD` |

### Trim only temp-style To Do markers

1. Choose Trim type `Crop`, set Text to `__`, and leave Position on Before.
2. In Only when, type `nm:temp|tmp mk:todo`.

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Pickup__TEMP` | `Pickup` |
| Chapter marker | `Pickup__FINAL` | `Pickup__FINAL` |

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
