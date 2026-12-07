---
title: "Metadata Tags"
icon: octicons/tag-24
---
# Metadata Tags

Several operation cards let you mix ordinary text with **Metadata Tags** such as `[Clip Name]` or `[Name]`. They appear in:

- [Find & Replace](/user-guide/operations/find-replace) — the replacement field
- [Prefix](/user-guide/operations/prefix) and [Suffix](/user-guide/operations/suffix)
- [Number Sequence](/user-guide/operations/number-sequence) — the base name when you are not using original names
- [Rename To](/user-guide/operations/rename-to) — the whole new name

## The tag field

The field is a small editor where each Metadata Tag is a chip.

- Press **+** to insert a tag at the caret (at the end until you place the caret).
- Chips delete and move as one character.
- ++return++ ends editing; ++tab++ moves on.
- Pasted line breaks become spaces.

!!! info "Info"
    Typed or pasted text is always literal. If you type `[MUSIC]`, it stays the characters `[MUSIC]` — it is never treated as a Metadata Tag. There is no escaping to learn.

## Available tags

| Tag | Meaning |
|-----|---------|
| `[Name]` | The name as the cards **above** this one left it |
| `[Original Name]` | The name when the file was opened, before any Apply |
| `[Event]` | The event that holds the row |
| `[Project]` | The project that holds the row |
| `[Clip Name]` | The clip a marker or note sits on, or a clip's own name |
| `[Timecode]` | When the row plays, as project timecode |
| `[Marker Type]` | Standard, To Do, Completed, or Chapter |
| `[Marker Name]` | A marker's name (for notes and for clips that carry markers) |
| `[Marker Note]` | A marker's note |
| `[Role]` | The first role's main part (for example Dialogue) |
| `[Caption Language]` | Caption language |
| `[Caption Format]` | Caption format (ITT, SRT, CEA-608) |

### Which row has which value

Every row fills the tags that make sense for its kind:

- A **clip**'s `[Clip Name]` is its own name; a **project**'s `[Project]` is its own name; a **marker**'s `[Marker Name]` is its own name.
- A marker name and its note can read each other; a note also has its marker's `[Marker Type]`.
- A clip, compound, multicam, or synchronised clip can read `[Marker Name]`, `[Marker Note]`, and `[Marker Type]` from the earliest **shown** marker directly on it — never a hidden marker, and never a marker buried inside another compound or multicam.

!!! info "Info"
    `[Event]` needs event information in the file. Dragging a project straight out of Final Cut Pro often has none, so the row shows **No Event**. File › Export XML from Final Cut Pro usually includes the event.

## Missing tags

If any Metadata Tag in a card has no value for a row, **that card leaves the row unchanged** — no half names such as `-Intro`. The New Name column shows a short grey note (for example **No Project**).

!!! info "Info"
    Find & Replace only treats missing tags as a skip when its Find text would actually match. If Find would not match anyway, the missing tag is ignored for that row.

!!! info "Info"
    Tag values are tidied slightly before use (line breaks become spaces, empty values count as missing). Only the chips you insert are Metadata Tags — typed brackets such as `[MUSIC]` stay ordinary text.

## Examples

| Goal | Example |
|------|---------|
| Keep the current name, add a clip prefix | Prefix `[Clip Name]_`, or Rename To `[Clip Name]_[Name]` |
| Scene-style marker labels | Rename To: `[Project]-[Marker Name]` |
| Replacement that keeps the found name's clip | Find `TEMP`, replace with `[Clip Name]` |
| Numbered base that includes the event | Number Sequence base: `[Event]` with Use original names off |

### Worked example — Rename To

Current marker name: `Pickup`  
Clip: `A001_C003`  
Project: `Scene_12`

Rename To: `[Project]_[Clip Name]_[Name]`

**New Name:** `Scene_12_A001_C003_Pickup`

### Worked example — missing tag

Same Rename To value on a browser compound clip that has no project:

The card shows **No Project** and leaves the Current Name untouched for that row.
