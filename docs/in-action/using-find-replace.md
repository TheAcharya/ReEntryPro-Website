---
title: "Using Find & Replace"
icon: octicons/video-24
social:
  cards_layout: branded-image
  cards_layout_options:
    background_image: docs/assets/content-banner-rp-fcp.png
---
# Using Find & Replace

![](/assets/content-banner-rp-fcp.png)
/// caption
///

## Final Cut Pro to ReEntry Pro

<video class="docs-videojs" controls playsinline preload="auto" width="1920">
  <source src="/assets/rp-in-action-using-find-replace.mp4" type="video/mp4">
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

### Rename every marker

1. Press ++cmd+1++ to show only Marker Names.
2. In the sidebar, choose [`Find & Replace`](/user-guide/operations/find-replace/) from the card's menu. A new stack starts with this card.
3. In Find, type the word to replace, such as `Marker`.
4. In Replace, type the new word, such as `Shot`.
5. Check the New Name column. The text being removed shows in red under Current Name, and the new text in green under New Name.
6. Save or send the names, as described in [ReEntry Pro to Final Cut Pro](#reentry-pro-to-final-cut-pro).

| Current Name | New Name |
|--------------|----------|
| `Marker 1` | `Shot 1` |
| `Marker 2` | `Shot 2` |

!!! info "Info"
    Find is matched ignoring letter case, so `marker` also finds `Marker`. Turn on `Case sensitive` to match the exact case.

## More Examples

### Replace only the first or last match

1. Set Find to `take` and Replace to `Take`.
2. Under Occurrence, choose First (or Last).

| Occurrence | Current Name | New Name |
|------------|--------------|----------|
| First | `take_take_take` | `Take_take_take` |
| Last | `take_take_take` | `take_take_Take` |

### Delete a word

1. Set Find to `_TEMP`.
2. Leave Replace empty.

| Current Name | New Name |
|--------------|----------|
| `Wide_TEMP` | `Wide` |

### Keep each name's letter case

1. Set Find to `cat` and Replace to `dog`.
2. Leave `Case sensitive` off and turn on `Match case`.

| Current Name | New Name |
|--------------|----------|
| `Cat and CAT and cat` | `Dog and DOG and dog` |

### Put the clip's name in

1. Press ++cmd+1++ for Marker Names.
2. Set Find to `TEMP`.
3. In Replace, press + and choose Clip Name.

| Current Name | Clip | New Name |
|--------------|------|----------|
| `TEMP` | `A001_C002` | `A001_C002` |

### Change only chapter markers in one project

1. Set Find to `Draft` and Replace to `Final`.
2. In Only when, type `mk:chapter pj:Scene 13`.

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker in Scene 13 | `Draft – intro` | `Final – intro` |
| To Do marker in Scene 13 | `Draft – fix` | `Draft – fix` |

Only when picks the rows this card changes; every other row passes through. See also [Operations › Only when](/user-guide/operations/#only-when).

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
