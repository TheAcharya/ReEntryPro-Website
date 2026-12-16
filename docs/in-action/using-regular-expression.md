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

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-regular-expression.mp4" type="video/mp4">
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

### Move a number to the front

1. Press ++cmd+1++ to show only Marker Names.
2. Choose [`Regular Expression`](/user-guide/operations/regular-expression/) from the card's menu.
3. In Pattern, type `^Marker\s+(\d+)$`. The brackets capture the number.
4. Look at the list: every row shows the problem Name cannot be empty. The pattern matches the whole name, and Replace with is still empty, so the whole name would be deleted.
5. In Replace with, type `$1 Marker`. `$1` puts the captured number back.
6. Check the New Name column, then save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | New Name |
|--------------|----------|
| `Marker 1` | `1 Marker` |
| `Marker 12` | `12 Marker` |

!!! info "Info"
    A problem row is never renamed: Apply, Save, and Send skip it. Fix the card, and the problem goes away.

## More Examples

### Remove a take number at the end

1. Set Pattern to `_Take\d+$`.
2. Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `WideShot_Take03` | `WideShot` |
| `CU_Take12` | `CU` |

### Pad single digits

1. Set Pattern to `(?<!\d)(\d)(?!\d)`.
2. Set Replace with to `0$1`.

| Current Name | New Name |
|--------------|----------|
| `Take 7` | `Take 07` |
| `Take 12` | `Take 12` |

### Swap two parts

1. Set Pattern to `^(Scene\d+)_(.+)$`.
2. Set Replace with to `$2-$1`.

| Current Name | New Name |
|--------------|----------|
| `Scene12_Wide` | `Wide-Scene12` |

### Patterns that need Case sensitive

1. Set Pattern to `([a-z])([A-Z])` and Replace with to `$1 $2`.
2. Turn on `Case sensitive`. Without it, `[a-z]` also matches capitals.

| Current Name | New Name |
|--------------|----------|
| `wideShotTwo` | `wide Shot Two` |

### Let an AI chat write the pattern

1. Copy the prompt from [Ask an AI chat for a pattern](/user-guide/operations/regular-expression/#ask-an-ai-chat-for-a-pattern).
2. Replace its example names with a few of your own, including one that should not change.
3. Paste the chat's Pattern and Replace with into the card, and set Case sensitive as it says.
4. Check several rows in the New Name column before you Apply.

More ready-made patterns are on the [Regular Expression](/user-guide/operations/regular-expression/#ready-made-patterns) page.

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
