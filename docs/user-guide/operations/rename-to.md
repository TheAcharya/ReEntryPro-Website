---
title: "Rename To"
icon: octicons/pencil-24
---
# Rename To

![Rename To](/assets/rp-operations-06.png)
/// caption
Rename To
///

Build the whole new name from typed text and [Metadata Tags](/user-guide/metadata-tags). Use it when the name should follow a pattern, such as project, clip, and name joined with underscores, or when a Prefix and a Suffix would work against each other.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [New name](#new-name) | The complete new name, from text, tags, or both. Starts as the `Name` tag <span class="md-badge">Default</span>, which changes nothing |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### New name

The complete new name. Type text, insert [Metadata Tags](/user-guide/metadata-tags) with the + button, or both.

It starts as the `Name` tag <span class="md-badge">Default</span>, the name as the cards above left it, so a new card changes nothing until you edit it. Keep `Name` to build around the current name, or remove it to replace the name completely.

!!! info "Info"
    `Name` is the in-progress name from the cards above. `Original Name` is the name as it was when the file was opened. Every other tag reads this row's own information, never another row's preview.

!!! info "Info"
    If any tag has no value for a row (for example No Project), that row keeps its whole name and a grey note says why. See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### A fixed name

New name `TBD`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `TBD` |

With no tags, every row the card reaches gets the same name.

#### Event, then the name

New name the `Event` tag, `/`, then the `Name` tag

| Current Name | Event | New Name |
|--------------|-------|----------|
| `Wide` | `Day_01` | `Day_01/Wide` |

### Patterns

Tags come from the + button; each one is explained in [Metadata Tags](/user-guide/metadata-tags).

#### Project, clip, and name

New name `Project`, `_`, `Clip Name`, `_`, `Name` (tags with typed underscores)

| Current Name | Project | Clip Name | New Name |
|--------------|---------|-----------|----------|
| `Wide` | `Sc12` | `A002_C001` | `Sc12_A002_C001_Wide` |

#### Clip and marker type

New name `Clip Name`, `␣·␣`, `Marker Type` (`␣` marks a space)

| Current Name | Clip Name | Marker type | New Name |
|--------------|-----------|-------------|----------|
| `TODO fix audio` | `Broll_01` | To Do | `Broll_01 · To Do` |

The `Marker Type` tag adds the type's name as text; [Marker Type](/user-guide/operations/marker-type) changes the type itself.

#### Project and marker name

New name `Project`, `-`, `Marker Name`

| Current Name | Project | New Name |
|--------------|---------|----------|
| `Pickup` | `Scene_12` | `Scene_12-Pickup` |

#### Caption format and language

New name `Caption Format`, `-`, `Caption Language`, `:␣`, `Name`

| Current Name | Caption | New Name |
|--------------|---------|----------|
| `Hello there` | ITT, English | `ITT-English: Hello there` |

Caption tags have values on caption rows only.

#### Reel and name

New name `Reel`, `_`, `Name`

| Row | Reel | Current Name | New Name |
|-----|------|--------------|----------|
| Clip | `A001` | `Wide` | `A001_Wide` |
| Clip | `A001` | `CU` | `A001_CU` |

!!! info "Info"
    On a clip row, `Clip Name` is the clip's own name, so `Clip Name` then `Name` repeats it (`Wide_Wide`). Use `Reel`, or another Info tag, for the roll.

### Edge cases

#### Default card

New name the `Name` tag (unchanged)

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide` |

#### Missing tag

New name `Project`, `_`, `Clip Name`, `_`, `Name`

| Current Name | Project | New Name |
|--------------|---------|----------|
| `Pickup` | *(none)* | `Pickup` · No Project |

One missing tag leaves the whole name unchanged.

### In the stack

#### Original Name and Name

Card 1, [Change Case](/user-guide/operations/change-case): UPPERCASE · Card 2: New name `Original Name`, `␣(`, `Name`, `)`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `wide` | `WIDE` | `wide (WIDE)` |

`Original Name` is the name at open; `Name` follows the cards above.

#### After Find & Replace

Card 1, [Find & Replace](/user-guide/operations/find-replace): Find `TEMP` · Replace `FINAL` · Card 2: New name `Clip Name`, `_`, `Name`

| Current Name | Clip Name | After card 1 | New Name |
|--------------|-----------|--------------|----------|
| `TEMP` | `A001_C003` | `FINAL` | `A001_C003_FINAL` |

Put clean-up cards above Rename To so `Name` picks up their result.

### With Applies to and Only when

#### Clips on one reel

Applies to `Clips` · Only when `re:A001` · New name `Reel`, `_`, `Name`

| Row | Reel | Current Name | New Name |
|-----|------|--------------|----------|
| Clip | `A001` | `Wide` | `A001_Wide` |
| Clip | `B001` | `OTS` | `OTS` |

#### Chapter markers

Only when `mk:chapter` · New name `CH:␣`, then `Name`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker | `Part 1` | `CH: Part 1` |
| Standard marker | `Sting` | `Sting` |

#### Every marker except chapters

Only when `kd:marker -mk:chapter` · New name `Marker Type`, `␣·␣`, `Name`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Fix audio` | `To Do · Fix audio` |
| Chapter marker | `Part 1` | `Part 1` |

#### Captions renamed earlier

Applies to `Captions` · Only when `st:applied` · New name `Caption Language`, `:␣`, `Name`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Caption applied earlier | `Hello there` | `English: Hello there` |
| Caption not yet renamed | `Good night` | `Good night` |

`st:applied` finds rows renamed by an earlier Apply since the file was opened.

#### Empty Scene fields

Show empty Info fields with `st:empty` in [Search](/user-guide/search).

Applies to `Metadata` · Only when `kd:scene st:empty` · New name `TBD`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Scene (empty) | *(empty)* | `TBD` |
| Scene | `13A` | `13A` |

A Metadata row's name is the field's value, so this fills the empty Scene fields.

#### Reel and camera angle

Applies to `Clips` · Only when `re:A001 an:A` · New name `Reel`, `_`, `Camera Angle`, `_`, `Name`

| Row | Reel, Camera Angle | Current Name | New Name |
|-----|--------------------|--------------|----------|
| Clip | `A001`, `A` | `Wide` | `A001_A_Wide` |
| Clip | `A001`, `B` | `Wide` | `Wide` |

!!! guide "[Using Rename To](/in-action/using-rename-to/)"
