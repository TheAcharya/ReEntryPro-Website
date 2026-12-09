---
title: "Metadata Tags"
icon: octicons/tag-24
---
# Metadata Tags

![](/assets/rp-main-04.png)
/// caption
Metadata Tags
///

Several operation cards let you mix ordinary text with **Metadata Tags** such as `Clip Name` or `Name`. They appear in:

- [Find & Replace](/user-guide/operations/find-replace) — the replacement field
- [Prefix](/user-guide/operations/prefix) and [Suffix](/user-guide/operations/suffix)
- [Number Sequence](/user-guide/operations/number-sequence) — the base name when you are not using original names
- [Rename To](/user-guide/operations/rename-to) — the whole new name

!!! info "Info"
    [Regular Expression](/user-guide/operations/regular-expression), [Trim](/user-guide/operations/trim), [Change Case](/user-guide/operations/change-case), [From List](/user-guide/operations/from-list), and [Marker Type](/user-guide/operations/marker-type) do not insert Metadata Tags. Pair them with Prefix, Suffix, Find & Replace, or Rename To when you need tags in the stack.

## The tag field

![](/assets/rp-main-05.png)
/// caption
Tag field
///

The field is a small editor where each Metadata Tag is a chip.

- Press **+** to insert a tag at the caret (at the end until you place the caret).
- Chips delete and move as one character.
- ++return++ ends editing; ++tab++ moves on.
- Pasted line breaks become spaces.

!!! info "Info"
    Typed or pasted text is always literal. If you type `[MUSIC]`, it stays the characters `[MUSIC]` — it is never treated as a Metadata Tag. There is no escaping to learn.

!!! info "Info"
    Press **+** to open the tag picker — Search tags, then groups. Return takes the first match. Info tags follow Final Cut's Info inspector order.

## Available tags

| Tag | Meaning |
|-----|---------|
| `Name` | The name as the cards **above** this one left it |
| `Original Name` | The name when the file was opened, before any Apply |
| `Event` | The event that holds the row |
| `Project` | The project that holds the row |
| `Clip Name` | The clip a marker or note sits on, or a clip's own name |
| `Timecode` | When the row plays, as project timecode |
| `Notes` | The clip's Info Notes (not a marker's note) |
| `Reel` | Reel |
| `Scene` | Scene |
| `Take` | Take |
| `Camera Angle` | Camera Angle |
| `Camera Name` | Camera Name (usually on the media file) |
| `Marker Type` | Standard, To Do, Completed, or Chapter |
| `Marker Name` | A marker's name (for notes and for clips that carry markers) |
| `Marker Note` | A marker's note |
| `Role` | The first role's main part (for example Dialogue) |
| `Caption Language` | Caption language |
| `Caption Format` | Caption format (ITT, SRT, CEA-608) |

!!! info "Info"
    `Name` updates as earlier cards run. Every other tag reads this row’s own details (as opened, plus any earlier Applies) — never another row’s New Name preview.

### Which row has which value

Every row fills the tags that make sense for its kind:

- A **clip**'s `Clip Name` is its own name; a **project**'s `Project` is its own name; a **marker**'s `Marker Name` is its own name.
- A marker name and its note can read each other; a note also has its marker's `Marker Type`.
- A clip, compound, multicam, or synchronised clip can read `Marker Name`, `Marker Note`, and `Marker Type` from the earliest **shown** marker directly on it — never a hidden marker, and never a marker buried inside another compound or multicam.
- Info tags (`Reel`, `Scene`, `Take`, `Camera Angle`, `Camera Name`, `Notes`) read a clip's own field, otherwise the field of what it plays. A marker or note reads the clip it sits on. Projects and captions have none.

!!! info "Info"
    `Event` needs event information in the file. Dragging a project straight out of Final Cut Pro often has none, so the row shows **No Event**. File › Export XML from Final Cut Pro usually includes the event.

!!! info "Info"
    Captions typically have `Caption Language` and `Caption Format` (and often `Role`) but not Reel/Scene/Take. Markers usually have `Marker Type` and can read the clip’s Info fields through the clip they sit on.

## Missing tags

If any Metadata Tag in a card has no value for a row, **that card leaves the row unchanged** — no half names such as `-Intro`. The New Name column shows a short grey note (for example **No Project**).

!!! info "Info"
    Find & Replace only treats missing tags as a skip when its Find text would actually match. If Find would not match anyway, the missing tag is ignored for that row.

!!! info "Info"
    Tag values are tidied slightly before use (line breaks become spaces, empty values count as missing). Only the chips you insert are Metadata Tags — typed brackets such as `[MUSIC]` stay ordinary text.

!!! info "Info"
    Narrow with [Only when](/user-guide/operations/#only-when) or [Search](/user-guide/search) (`sc:*`, `pj:Scene 13`, and so on) when some rows lack a tag you need — so the card never attempts those rows.

## Quick recipes

| Goal | Example |
|------|---------|
| Keep the current name, add a clip prefix | Prefix `Clip Name`_, or Rename To `Clip Name`_`Name` |
| Scene-style marker labels | Rename To: `Project`-`Marker Name` |
| Replacement that keeps the found name's clip | Find `TEMP`, replace with `Clip Name` |
| Numbered base that includes the event | Number Sequence base: `Event` with Use original names off |
| Stamp timecode on a marker | Suffix ` @` then `Timecode` |
| Caption language in the name | Rename To: `Caption Language`: `Name` |
| Marker type in parentheses | Suffix ` (` then `Marker Type` then `)` |
| Recover the opened spelling | Rename To: `Original Name` (after other cards changed `Name`) |

## Examples

### Prefix with Clip Name

Suppose the Current Name is `Pickup` and that row’s Clip Name is `A001_C004`. In [Prefix](/user-guide/operations/prefix), insert `Clip Name`, then type `_`. The New Name becomes `A001_C004_Pickup`.

!!! info "Info"
    On a clip row, `Clip Name` is the clip’s own name — so Prefix `Clip Name`_ on a clip called `A001_C004` yields `A001_C004_A001_C004` unless you intended that. Prefer `Name` or other tags on clip rows when you only want the current spelling once.

### Suffix with Marker Type and Timecode

Suppose a To Do marker is named `Fix gate` and plays at `01:02:15:08`. In [Suffix](/user-guide/operations/suffix), type ` (`, insert `Marker Type`, type `) @`, then insert `Timecode`. The New Name becomes `Fix gate (To Do) @01:02:15:08`.

!!! info "Info"
    If Timecode is missing (for example some browser-only rows), the whole Suffix card skips that row with **No Timecode**. Put `in:timeline` on **Only when** when only timeline rows should receive the stamp.

### Find & Replace with a tag in Replace

Suppose the Current Name is `TEMP` and the Clip Name is `A001_C002`. In [Find & Replace](/user-guide/operations/find-replace), set **Find** to `TEMP` and insert `Clip Name` into **Replace**. The New Name becomes `A001_C002`.

!!! info "Info"
    Tags in **Replace** resolve only when Find matches. You can mix text and tags (`FINAL_` then `Clip Name`). For a full rebuild with several tags and no Find step, [Rename To](/user-guide/operations/rename-to) is usually clearer.

### Rename To — project, clip, and name

Current marker name: `Pickup`  
Clip: `A001_C003`  
Project: `Scene_12`

In [Rename To](/user-guide/operations/rename-to), build `Project`_`Clip Name`_`Name`.

**New Name:** `Scene_12_A001_C003_Pickup`

!!! info "Info"
    Typed underscores and spaces between chips are literal separators. Change Case above Rename To affects `Name` if that tag is included, but not `Project` or `Clip Name` values read from metadata.

### Rename To — Original Name vs Name

Suppose earlier cards turned the name into `WIDE`, while the Original Name at open was `wide_shot`. Build Rename To as `Original Name`, then ` (`, then `Name`, then `)`. The New Name becomes `wide_shot (WIDE)`.

!!! info "Info"
    `Original Name` is frozen at open (before Apply). `Name` is whatever the cards above this one produced. After Apply, both may match until you change the stack again.

### Rename To — captions

Suppose an English ITT caption reads `Hello there`. Build Rename To as `Caption Format`, then `-`, then `Caption Language`, then `: `, then `Name`. The New Name becomes `ITT-English: Hello there`.

!!! info "Info"
    Tick **Captions** under **Applies to**, or set **Only when** to `kd:caption`, so marker and clip rows are not asked for caption tags they do not have.

### Number Sequence base with Project

Turn **Use original names** off on [Number Sequence](/user-guide/operations/number-sequence), insert `Project` into **Base name**, set **Location** to After name, and **Separator** to Space. Rows in project `Scene_12` become `Scene_12 01`, `Scene_12 02`, and so on.

!!! info "Info"
    A row without Project keeps its name for that card, but it still takes its place in the count, so the numbering shows a gap there. Set **Only when** to `pj:*` (or Search `pj:*`) so only rows with a project are counted and the numbers run without gaps.

### Missing tag — No Project

Same Rename To value (`Project`_`Clip Name`_`Name`) on a browser compound clip that has no project:

The card shows **No Project** and leaves the Current Name untouched for that row.

!!! info "Info"
    Other selected rows that have every required tag still rename. Missing tags are per row, not a hard stop for the whole Apply.

### Stack — Find & Replace then Rename To

Suppose the Current Name at open is `TEMP` and the Clip Name is `A001_C003`. Put Find & Replace above Rename To: Find `TEMP`, Replace `FINAL`. Then set **Rename To** to `Clip Name`_`Name`. The New Name becomes `A001_C003_FINAL`.

!!! info "Info"
    `Name` inside Rename To is the result after Find & Replace. Tags other than `Name` still read the row’s metadata, not the Find text.

### Only when — tags only on matching rows

Suppose some markers sit in Scene `13A` and others do not. Set **Only when** to `sc:13A` on a Prefix card that uses `Scene`_`Name`. Markers without Scene never attempt the tag, so they keep their Current Names instead of showing **No Scene**.

!!! info "Info"
    Search `sc:13A` would hide other rows from every card. Prefer **Only when** when the filter should stay with a saved operation — see [Search vs Only when](/user-guide/operations/#only-when).

### Marker Name on a clip

Suppose a clip carries an earliest shown marker named `Beat 1`. On that clip row, a Rename To pattern of `Clip Name` · `Marker Name` can become `A001_C002 · Beat 1`.

!!! info "Info"
    The clip reads the earliest **shown** marker directly on it — hidden markers (`st:hidden`) and markers inside nested compounds are ignored. If no suitable marker exists, `Marker Name` is missing and the card skips the row.

### Role on captions or clips

Suppose a dialogue caption should be labelled by role. Build Suffix as ` — ` then `Role`, or Rename To as `Role`: `Name`. A role main part such as Dialogue yields names like `Hello — Dialogue`.

!!! info "Info"
    `Role` uses the first role’s main part. Rows with no role show **No Role** and skip that card. Pair with **Only when** `rl:dialogue` when only dialogue should be rewritten.

### Typed brackets stay literal

In Prefix, Suffix, Rename To, or Find & Replace’s replacement, anything you type is ordinary text. Typing `[Project]` or `$1` never becomes a chip. Only **+** (or the tag picker) inserts a Metadata Tag.

!!! info "Info"
    That means you can keep Final Cut-style labels such as `[MUSIC]` in a name without the app treating them as tags. See also [Prefix](/user-guide/operations/prefix) and [Suffix](/user-guide/operations/suffix).

!!! guide "[Rename To](/user-guide/operations/rename-to) · [Prefix](/user-guide/operations/prefix) · [Suffix](/user-guide/operations/suffix) · [Find & Replace](/user-guide/operations/find-replace) · [Number Sequence](/user-guide/operations/number-sequence)"
