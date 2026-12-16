---
title: "Using From List"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using From List

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-from-list.mp4" type="video/mp4">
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

### Paste a list of new names

1. Press ++cmd+1++ to show only Marker Names.
2. Choose [`From List`](/user-guide/operations/from-list/) from the card's menu.
3. Type or paste the new names in Names, one per line, in the order the rows are listed.
4. Check the status line under the list: it says how the list was read and how many rows it renames.
5. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | New Name |
|--------------|----------|
| `Marker 1` | `Intro` |
| `Marker 2` | `Interview` |
| `Marker 3` | `Outro` |

!!! info "Info"
    A row past the end of the list keeps its name, with the note No list entry.

## More Examples

### Old and new names in pairs

1. In Names, type one pair per line, such as `Room tone → RT`. A comma or tab works in place of `→`.

| Current Name | New Name |
|--------------|----------|
| `Room tone` | `RT` |
| `Footsteps` | `Footsteps` |

Every row with that exact name is renamed.

### Round trip through a spreadsheet

1. Choose `File` → `Export Current Names…` (++option+shift+cmd+e++) and save the CSV.
2. Open it in Numbers or Excel, and edit only the New Name column.
3. On a From List card, choose `Import…` and pick the file.

| Current Name | New Name in the sheet | Result |
|--------------|-----------------------|--------|
| `Room tone` | `Room tone 1` | `Room tone 1` |
| `Room tone` | `Room tone 2` | `Room tone 2` |

Each line matches its row by an ID, so rows with the same name can get different names.

### Number dialogue captions in play order

1. Choose Applies to `Captions`, and set Only when to `rl:dialogue`.
2. Set List to `In Order` and Order to `Timeline Order`.
3. In Names, type `DX-01`, `DX-02`, one per line.

| Row | Plays at | New Name |
|-----|----------|----------|
| Dialogue caption | `00:00:02:00` | `DX-01` |
| Dialogue caption | `00:00:10:00` | `DX-02` |

### Fill empty Reel fields

1. Type `st:empty` in Search, so empty Info fields appear.
2. Set Only when to `kd:reel st:empty`.
3. In Names, type `A001`, `A002`, one per line.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Reel (empty) | *(empty)* | `A001` |
| Reel (empty) | *(empty)* | `A002` |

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
