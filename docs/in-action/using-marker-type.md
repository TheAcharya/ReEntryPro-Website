---
title: "Using Marker Type"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Marker Type

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-marker-type.mp4" type="video/mp4">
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

### Complete every To Do

1. Press ++cmd+1++ to show only Marker Names.
2. Choose [`Marker Type`](/user-guide/operations/marker-type/) from the card's menu.
3. Set From to `To Do` and To to `Completed`.
4. Check the New Name column: each change shows as a green `To Do → Completed` line under the name.
5. Save or send, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Type | Current Name | New type |
|------|--------------|----------|
| To Do | `Fix colour` | Completed |
| Chapter | `Intro` | Chapter |

!!! info "Info"
    Marker Type changes only marker names, so it has no Applies to. Use From to choose by type, and Only when for anything else.

## More Examples

### Promote Standard markers to chapters

1. Set From to `Standard` and To to `Chapter`.

| Type | New type |
|------|----------|
| Standard | Chapter |
| To Do | To Do |

### Rename and change type in one Apply

1. On the first card, choose Suffix and type `␣✓`.
2. Press `Add Operation`, choose Marker Type, and set From `To Do` and To `Completed`.

| Type | Current Name | New Name |
|------|--------------|----------|
| To Do | `Fix colour` | `Fix colour ✓` · `To Do → Completed` |

### Complete the to-dos on one clip

1. Set Only when to `cl:Broll_01`.
2. Set From to `To Do` and To to `Completed`.

| Clip | Type | New type |
|------|------|----------|
| `Broll_01` | To Do | Completed |
| `Broll_02` | To Do | To Do |

### Two type changes in a row

1. On the first card, set From `To Do` and To `Completed`.
2. Press `Add Operation`, choose Marker Type, and set From `Completed` and To `Chapter`.

| Type | After card 1 | New type |
|------|--------------|----------|
| To Do | Completed | Chapter |

The second card sees the type the first card left.

## ReEntry Pro to Final Cut Pro

When the New Name column looks right, choose how to keep the names:

| Button | Shortcut | What it does |
|--------|----------|--------------|
| Apply | ++cmd+s++ | Changes the names inside **ReEntry Pro**. Nothing is written yet, and `Edit` → `Undo Rename` takes it back |
| Send to Final Cut Pro | ++option+cmd+s++ | Writes a renamed copy and opens it in Final Cut Pro, which asks which library to import it into |
| Save | ++shift+cmd+s++ | Writes a new `.fcpxmld` or `.fcpxml` file. Bring it into Final Cut Pro with `File` → `Import` → `XML…` |

!!! info "Info"
    Save and Send include the preview, so you can skip Apply. The file you opened is never changed.

!!! warning "Warning"
    When the only change is Standard to To Do, Final Cut Pro may skip it when the copy goes back into the library it came from. Use `Send to Final Cut Pro as New Copy` (++option+shift+cmd+s++, or hold ++option++ and click Send) to bring it in as a new event beside the original. See also [Troubleshooting › Changes do not come back into Final Cut Pro](/troubleshooting/#changes-do-not-come-back-into-final-cut-pro).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.
