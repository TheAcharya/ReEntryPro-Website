---
title: "Suffix"
icon: octicons/move-to-end-24
---
# Suffix

![Suffix](/assets/rp-operations-04.png)
/// caption
Suffix
///

Add text to the end of the name. The text can mix what you type with [Metadata Tags](/user-guide/metadata-tags).

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Suffix](#suffix_1) | Text, tags, or both, added after the name; empty adds nothing |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Suffix

The text to add after the name. Type text, insert [Metadata Tags](/user-guide/metadata-tags) with the + button, or both. Empty adds nothing.

!!! info "Info"
    What you type is always kept as typed, including spaces, brackets, slashes, and colons. Only a tag inserted with + is a tag; typing `[Project]` gives the text `[Project]`.

!!! info "Info"
    If a tag has no value for a row (for example No Timecode), that row keeps its name and a grey note says why. See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

!!! info "Info"
    On a caption or note with several lines, the suffix goes at the end of the last line.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Fixed text

Suffix `_v2`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide_v2` |

#### Special characters

Suffix `/B:C`

| Current Name | New Name |
|--------------|----------|
| `A.1` | `A.1/B:C` |

Slashes and colons are kept as typed.

### Tags

Tags come from the + button; each one is explained in [Metadata Tags](/user-guide/metadata-tags).

#### Marker type

Suffix `␣(`, the `Marker Type` tag, then `)` (`␣` marks a space)

| Current Name | Marker type | New Name |
|--------------|-------------|----------|
| `Pickup audio` | To Do | `Pickup audio (To Do)` |

The tag adds the type's name as text. To change the type itself, use [Marker Type](/user-guide/operations/marker-type).

#### Timecode

Suffix `␣@`, then the `Timecode` tag

| Current Name | Timecode | New Name |
|--------------|----------|----------|
| `Reaction` | `01:02:15:08` | `Reaction @01:02:15:08` |

Timecode is where the row plays on its project's timeline.

### Edge cases

#### Empty Suffix

Suffix empty

| Current Name | New Name |
|--------------|----------|
| `Interview` | `Interview` |

#### Typed brackets stay as text

Suffix `␣[Project]`

| Current Name | New Name |
|--------------|----------|
| `Take` | `Take [Project]` |

#### Missing tag

Suffix `␣@`, then the `Timecode` tag

| Current Name | Timecode | New Name |
|--------------|----------|----------|
| `Reaction` | *(none, a browser clip)* | `Reaction` · No Timecode |

The row keeps its name, with a grey note.

### In the stack

#### Two Suffix cards

Card 1: Suffix `␣1` · Card 2: Suffix `␣2`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `Take` | `Take 1` | `Take 1 2` |

Cards run from top to bottom, so the lower card's suffix ends up last. For unique numbers, use [Number Sequence](/user-guide/operations/number-sequence).

#### With Marker Type

Card 1: Suffix `␣✓` · Only when `mk:todo` · Card 2, [Marker Type](/user-guide/operations/marker-type): From `To Do` · To `Completed`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Fix colour` | `Fix colour ✓` · `To Do → Completed` |
| Chapter marker | `Part 1` | `Part 1` |

One Apply changes the name and the type. Only when stops chapters gaining the tick.

### With Applies to and Only when

#### Dialogue captions

Applies to `Captions` · Only when `rl:dialogue` · Suffix `_DX`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Dialogue caption | `Line 1` | `Line 1_DX` |
| Narration caption | `Line 2` | `Line 2` |

#### To Do markers in one project

Only when `mk:todo pj:Scene 13` · Suffix `␣(pending)`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker in Scene 13 | `Fix colour` | `Fix colour (pending)` |
| Completed marker in Scene 13 | `Fix gate` | `Fix gate` |

#### Every marker except chapters

Applies to `Marker Names` · Only when `-mk:chapter` · Suffix `␣✓`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Fix wind` | `Fix wind ✓` |
| Chapter marker | `Part 1` | `Part 1` |

#### Temp-style names of any kind

Only when `nm:temp|tmp` · Suffix `_FINAL`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Clip | `Broll_TEMP` | `Broll_TEMP_FINAL` |
| Marker | `Broll_TEMP` | `Broll_TEMP_FINAL` |
| Clip | `Broll_FINAL` | `Broll_FINAL` |

To replace `TEMP` rather than add to it, use [Find & Replace](/user-guide/operations/find-replace).

#### One scene and take

Only when `sc:13A tk:3` · Suffix `_T3`

| Row | Scene, Take | Current Name | New Name |
|-----|-------------|--------------|----------|
| Clip | `13A`, `3` | `Reaction` | `Reaction_T3` |
| Clip | `13A`, `4` | `Reaction` | `Reaction` |

Rows with the same name are told apart by their Info fields.

#### Audio clips

Applies to `Clips` · Only when `kd:audio` · Suffix `_SFX`

| Row | Media | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | Audio only | `Door slam` | `Door slam_SFX` |
| Clip | Video with audio | `Wide` | `Wide` |

`kd:audio` finds audio-only clips; `kd:still`, `kd:image`, and `kd:video` find the other media types.

#### Marker notes on one clip

Applies to `Marker Notes` · Only when `cl:A001_C002` · Suffix `␣· check`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Note on A001_C002 | `Need ADR` | `Need ADR · check` |
| Note on another clip | `Need ADR` | `Need ADR` |

Marker Notes changes the note; tick Marker Names to change the marker's name.

!!! guide "[Using Suffix](/in-action/using-suffix/)"
