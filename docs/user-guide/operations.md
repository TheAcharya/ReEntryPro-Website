---
title: "Operations"
icon: octicons/list-unordered-24
---
# Operations

![Operation Stack](/assets/rp-main-04.png)
/// caption
Operation Stack
///

The left sidebar holds your operation stack — the ordered list of rename cards that build the New Name preview. Cards run top to bottom. Each card sees the name the card above produced.

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

## Anatomy of the sidebar

| Control | Role |
|---------|------|
| Save | Saves the current stack as a named operation |
| Load | Opens a saved operation, or Open Preference Folder |
| Number shelf | Circles down the left edge — one per card — for jumping, turning off, moving, or removing |
| Cards | Mode, on/off switch, Applies to, Only when, parameters, Reset, and Help (`?`) |
| Add Operation | Appends a new card at the bottom, up to 50 cards |

A new card is outlined briefly so you can see where it landed. Clicking a shelf circle scrolls that card into view and outlines it the same way.

!!! info "Info"
    A stack holds between 1 and 50 cards. The last card cannot be removed (use Reset, or switch it off, to start again), and at 50 cards Add Operation dims. A saved operation with more than 50 cards still loads in full.

## Operation types

| Operation | Purpose |
|-----------|---------|
| [Find & Replace](/user-guide/operations/find-replace) | Find text in a name and replace it — optionally with [Metadata Tags](/user-guide/metadata-tags) |
| [Regular Expression](/user-guide/operations/regular-expression) | Match and rewrite names with a regular expression |
| [Trim](/user-guide/operations/trim) | Remove part of a name — crop, spaces, character range, and more |
| [Suffix](/user-guide/operations/suffix) | Add text or Metadata Tags at the end of a name |
| [Prefix](/user-guide/operations/prefix) | Add text or Metadata Tags at the start of a name |
| [Rename To](/user-guide/operations/rename-to) | Build the whole new name from text and [Metadata Tags](/user-guide/metadata-tags) |
| [Change Case](/user-guide/operations/change-case) | Switch letter case — UPPERCASE, Title Case, snake_case, and more |
| [Number Sequence](/user-guide/operations/number-sequence) | Add a running number before or after the name |
| [Marker Type](/user-guide/operations/marker-type) | Change a marker's type without changing its name |
| [From List](/user-guide/operations/from-list) | Rename from a pasted or imported list, or from [Export Current Names](/user-guide/main-window/#export-current-names) |

Shared [Metadata Tags](/user-guide/metadata-tags) power Suffix, Prefix, Find & Replace's replacement, Number Sequence's base name, and Rename To.

## On and off

Each card has a switch in its header (and Turn Off / Turn On in the context menu and on the shelf).

- An off card is skipped everywhere — names, marker types, sequence counts, and tags.
- Every value stays on the card, dimmed but editable, so turning it back on restores it exactly.
- Reset keeps the on/off state.

## Applies to

![Applies to](/assets/rp-main-05.png)
/// caption
Applies to
///

Every card except Marker Type has an Applies to field under its header.

- All Items <span class="md-badge">Default</span> — the card runs on every selected, visible row.
- Or tick any set of kinds (Marker Names, Clips, Captions, and so on).

Applies to works like the toolbar filter inside one card, with three differences:

1. You can tick several kinds.
2. It does not hide rows in the list.
3. It only narrows — a card never reaches a row the selection, the kind filter, or Search has already left out.

A row outside a card's scope passes through that card unchanged. A Number Sequence or From List (In Order) card counts only the rows it applies to, and each such card keeps its own count.

!!! info "Info"
    Marker Type always targets marker name rows only. It has no Applies to field.

## Only when

![Only when](/assets/rp-main-06.png)
/// caption
Only when
///

Every card — including Marker Type — has an Only when field under Applies to. It holds a [Search](/user-guide/search) query that a row must match for this card to change it. Empty means every row the card already reaches.

Useful codes (same syntax as Search): `mk:chapter`, `mk:todo`, `sc:*`, `-sc:*`, `nm:temp|tmp`, `kd:marker -mk:chapter`, `cl:A001_C002`, `pj:Scene 13`, `st:empty`, `rl:dialogue`, `kd:audio`, `kd:angle`, `in:multicam`.

Only when only narrows, like Applies to. Rows it does not find pass through that card unchanged. The query is tested on each row as it is before the cards run (the Current Name column) — not on the New Name preview — so a card's rows do not depend on what earlier cards did.

The two look alike but work at different levels. Search decides which rows the whole stack can touch. Only when decides which of those rows one card touches.

```mermaid
flowchart TD
    Row["A row in the list"] --> Reach{"Selected<br/>and shown?"}
    Reach -- "No" --> Untouched["No card<br/>changes it"]
    Reach -- "Yes" --> Kind{"Kind in<br/>Applies to?"}
    Kind -- "No" --> Pass["Passes through<br/>unchanged"]
    Kind -- "Yes" --> When{"Found by<br/>Only when?"}
    When -- "No" --> Pass
    When -- "Yes" --> Change["This card<br/>changes it"]
    Pass --> Next["Next card"]
    Change --> Next
```

| | Search field: `mk:chapter` | Only when: `mk:chapter` |
|--|--|--|
| What you see | The list shows only Chapter markers; everything else is hidden | The list still shows every row; nothing is hidden |
| Which cards it affects | All cards — only visible rows are renamed | That one card; other cards still run on every selected row |
| Apply | Renames only the visible, selected rows | Renames every selected row; each card uses its own rows |
| Saved with the operation | No — it is your current view | Yes — saved and loaded with the card |
| Number Sequence | Counts only the visible rows | That card counts only the rows its condition finds |

### When the result is the same

With a single card, Search `mk:chapter` and Only when `mk:chapter` rename the same rows. The difference is only visual — whether other rows stay on screen.

### When they differ

A multi-card stack can do what Search alone cannot, in one Apply:

1. Prefix `CH – `, Only when `mk:chapter`
2. Prefix `TODO – `, Only when `mk:todo`
3. Find & Replace `Draft` → `Final`, with Only when empty so every selected row is eligible

One Apply can yield names such as `CH – Chapter 1`, `TODO – Fix gate`, and `Final 1`. Doing that with Search alone would need three separate passes.

### Using both together

Put `cl:Broll_01` in Search to narrow the workspace to that clip and its markers. Then use Only when on each card to split chapters (`mk:chapter`) from to-dos (`mk:todo`) inside that set.

### Rule of thumb

- Search — “I only want to work on these rows right now.”
- Only when — “This step of the recipe applies only to these rows, and it should stay that way every time the operation is loaded.”

Press the `i` button beside Only when for the same short-code cheat sheet as Search.

## Stack editing

- To reorder a card, Control-click (or right-click) the card or its circle on the number shelf, then choose `Move Up` or `Move Down`. Each moves the card one place. Cards cannot be dragged.
- To remove a card, click the `×` in its header, or choose `Remove this operation` from the same menu. The last card cannot be removed.
- Reset restores the current mode's default values (and the current Trim subtype's defaults). Applies to and Only when are left as they are.
- Changing a card's mode keeps the values each mode had, so switching back restores them.

??? video "Stack editing"

    <video class="docs-videojs" controls playsinline preload="auto" width="1920">
      <source src="/assets/rp-main-07.mp4" type="video/mp4">
    Your browser does not support the video tag.
    </video>

!!! info "Info"
    A new Trim card starts on Crop. A new Number Sequence card starts with `Use original names` on, numbering each row's own name; Reset puts it back on.

## Live preview

The New Name column updates as you edit. Problem rows (empty names, invalid patterns, caption line counts, locked captions that would change, and so on) show in the problems sheet and are skipped by Apply.

Grey notes under New Name — such as No Project — mean a [Metadata Tag](/user-guide/metadata-tags) had no value for that row, so that card left the name alone rather than writing half a name.

## Saved operations

Save (sidebar or `Operation` → `Save Operation`) stores the current stack under a name. Names are unique ignoring case; saving over an existing name asks before replacing.

Load replaces the stack. If you have unsaved card changes, Load asks before replacing them.

!!! info "Info"
    Manage names and delete saved operations in [Settings › Operations](/user-guide/settings/#operations). Open Preference Folder (from Load, or from Settings) if you want a Finder backup of your saved stacks.

## How Apply uses the stack

1. Build the stack and check the preview.
2. Confirm the right rows are selected and visible.
3. Press `Apply` (++cmd+s++) — see also [Main Window](/user-guide/main-window/#apply-save-and-send).
4. Save or Send when you want a file on disk.

!!! info "Info"
    Apply stays unavailable until something changes — the stack, selection, kind filter, Search, or Undo.
