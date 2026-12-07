---
title: "Operations"
icon: octicons/server-24
---
# Operations

The left sidebar holds your **operation stack** — the ordered list of rename cards that build the New Name preview. Cards run **top to bottom**. Each card sees the name the card above produced.

## Anatomy of the sidebar

| Control | Role |
|---------|------|
| **Save** | Saves the current stack as a named operation |
| **Load** | Opens a saved operation, or Open Preference Folder |
| **Number shelf** | Circles down the left edge — one per card — for jumping, turning off, moving, or removing |
| **Cards** | Mode, on/off switch, Applies to, parameters, Reset, and Help (`?`) |
| **Add Operation** | Appends a new card at the bottom |

A new card is outlined briefly so you can see where it landed. Clicking a shelf circle scrolls that card into view and outlines it the same way.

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

Shared [Metadata Tags](/user-guide/metadata-tags) power Prefix, Suffix, Find & Replace's replacement, Number Sequence's base name, and Rename To.

## On and off

Each card has a switch in its header (and Turn Off / Turn On in the context menu and on the shelf).

- An **off** card is skipped everywhere — names, marker types, sequence counts, and tags.
- Every value stays on the card, dimmed but editable, so turning it back on restores it exactly.
- Reset keeps the on/off state.

## Applies to

Every card except Marker Type has an **Applies to** field under its header.

- **All Items** (default) — the card runs on every selected, visible row.
- Or tick any set of kinds (Marker Names, Clips, Captions, and so on).

Applies to works like the toolbar filter **inside one card**, with three differences:

1. You can tick several kinds.
2. It does not hide rows in the list.
3. It only **narrows** — a card never reaches a row the selection, the kind filter, or Search has already left out.

A row outside a card's scope passes through that card unchanged. A Number Sequence card counts only the rows it applies to, and each sequence card keeps its own count.

!!! info "Info"
    Marker Type always targets marker name rows only. It has no Applies to field.

## Stack editing

- **Move Up / Move Down** — context menu on the card or shelf.
- **Remove** — context menu.
- **Reset** — restores the current mode's default values (and the current Trim subtype's defaults). Applies to is left as it is.
- Changing mode resets that card to the new mode's defaults.

!!! info "Info"
    A new Trim card starts on **Crop**. A card switched to Number Sequence starts with **Use original names** on.

## Live preview

The New Name column updates as you edit. Problem rows (empty names, invalid patterns, caption line counts, locked captions that would change, and so on) show in the problems sheet and are skipped by Apply.

Grey notes under New Name — such as **No Project** — mean a [Metadata Tag](/user-guide/metadata-tags) had no value for that row, so that card left the name alone rather than writing half a name.

## Saved operations

**Save** (sidebar or Operation › Save Operation) stores the current stack under a name. Names are unique ignoring case; saving over an existing name asks before replacing.

**Load** replaces the stack. If you have unsaved card changes, Load asks before replacing them.

!!! info "Info"
    Manage names and delete saved operations in [Settings › Operations](/user-guide/settings/#operations). Open Preference Folder (from Load, or from Settings) if you want a Finder backup of your saved stacks.

## How Apply uses the stack

1. Build the stack and check the preview.
2. Confirm the right rows are selected and visible.
3. Press **Apply** (++cmd+s++) — see [Main Window](/user-guide/main-window/#apply-save-and-send).
4. **Save** or **Send** when you want a file on disk.

!!! info "Info"
    Apply stays unavailable until something changes — the stack, selection, kind filter, Search, or Undo.
