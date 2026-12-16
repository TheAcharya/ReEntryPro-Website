---
title: "Using Rename To"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Rename To

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-rename-to.mp4" type="video/mp4">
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

### Rebuild marker names from their project and clip

1. Press ++cmd+1++ to show only Marker Names.
2. Choose [`Rename To`](/user-guide/operations/rename-to/) from the card's menu. New name starts as the Name tag, so nothing changes yet.
3. Click before the Name tag. Press + and choose Project, type `_`, press + and choose Clip Name, and type `_`.
4. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | Project | Clip | New Name |
|--------------|---------|------|----------|
| `Pickup` | `Scene_12` | `A001_C003` | `Scene_12_A001_C003_Pickup` |

!!! info "Info"
    If any tag has no value for a row, that row keeps its whole name, with a grey note such as No Project.

!!! info "Info"
    Press + to open the tag picker, then type part of a tag's name, such as `clip` or `frame`, to narrow the list. Press ++return++ to insert the first match. See also [Metadata Tags](/user-guide/metadata-tags).

## More Examples

### One name for every row

1. Delete the Name tag and type a new name, such as `TBD`.

| Current Name | New Name |
|--------------|----------|
| `Wide` | `TBD` |

### Label markers with their type

1. Press ++cmd+1++ for Marker Names.
2. Set New name to the Marker Type tag, `␣·␣`, and the Name tag.

| Type | Current Name | New Name |
|------|--------------|----------|
| To Do | `Fix audio` | `To Do · Fix audio` |

### Captions with their language

1. Press ++cmd+8++ for Captions.
2. Set New name to Caption Format, `-`, Caption Language, `:␣`, and Name.

| Caption | Current Name | New Name |
|---------|--------------|----------|
| ITT, English | `Hello there` | `ITT-English: Hello there` |

### Fill empty Scene fields

1. Type `st:empty` in Search, so empty Info fields appear.
2. Press ++cmd+9++ for Metadata.
3. Set Only when to `kd:scene st:empty`.
4. Delete the Name tag and type `TBD`.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Scene (empty) | *(empty)* | `TBD` |
| Scene | `13A` | `13A` |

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
