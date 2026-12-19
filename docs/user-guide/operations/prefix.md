---
title: "Prefix"
icon: octicons/move-to-start-24
---
# Prefix

![Prefix](/assets/rp-operations-05.png)
/// caption
Prefix
///

Add text to the start of the name. The text can mix what you type with [Metadata Tags](/user-guide/metadata-tags).

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Prefix](#prefix_1) | Text, tags, or both, added in front of the name; empty adds nothing |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Prefix

The text to add in front of the name. Type text, insert [Metadata Tags](/user-guide/metadata-tags) with the + button, or both. Empty adds nothing.

!!! info "Info"
    What you type is always kept as typed, including spaces, brackets, and `$1`. Only a tag inserted with + is a tag; typing `[Project]` gives the text `[Project]`.

!!! info "Info"
    If a tag has no value for a row (for example No Project), that row keeps its name and a grey note says why. See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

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

Prefix `Sc12_`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Sc12_Wide` |

#### Text with a space

Prefix `Draft␣` (`␣` marks a space)

| Current Name | New Name |
|--------------|----------|
| `Interview` | `Draft Interview` |

Spaces you type are kept.

### Tags

Tags come from the + button; each one is explained in [Metadata Tags](/user-guide/metadata-tags).

#### Clip name

Prefix the `Clip Name` tag, then `_`

| Current Name | Clip Name | New Name |
|--------------|-----------|----------|
| `Pickup` | `A001_C004` | `A001_C004_Pickup` |

#### Project and a separator

Prefix the `Project` tag, then `-`

| Current Name | Project | New Name |
|--------------|---------|----------|
| `OTS` | `Scene_09` | `Scene_09-OTS` |

Each row reads its own project.

### Edge cases

#### Empty Prefix

Prefix empty

| Current Name | New Name |
|--------------|----------|
| `Interview` | `Interview` |

#### Typed brackets stay as text

| Prefix | Current Name | New Name |
|--------|--------------|----------|
| `$1␣` | `Take` | `$1 Take` |
| `[MUSIC]_` | `Take` | `[MUSIC]_Take` |

#### Missing tag

Prefix the `Project` tag, then `-`

| Current Name | Project | New Name |
|--------------|---------|----------|
| `Wide` | *(none)* | `Wide` · No Project |

The row keeps its name, with a grey note.

### In the stack

#### Two Prefix cards

Card 1: Prefix `A␣` · Card 2: Prefix `B␣`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `Take` | `A Take` | `B A Take` |

Cards run from top to bottom, so the lower card's prefix ends up first.

#### Chapter and To Do prefixes

Card 1: Prefix `CH – ` · Only when `mk:chapter` · Card 2: Prefix `TODO – ` · Only when `mk:todo`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker | `Intro` | `CH – Intro` |
| To Do marker | `Fix gate` | `TODO – Fix gate` |
| Clip | `Wide` | `Wide` |

Two cards with different Only when give different prefixes in one Apply.

### With Applies to and Only when

#### Timeline markers only

Only when `in:timeline kd:marker` · Prefix `TL_`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker on a timeline | `Pickup` | `TL_Pickup` |
| Clip in the browser | `A001_C002` | `A001_C002` |

`in:timeline` is anything inside a project; `in:browser` is everything else.

#### Every marker except chapters

Applies to `Marker Names` · Only when `-mk:chapter` · Prefix `M_`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Standard marker | `Sting` | `M_Sting` |
| Chapter marker | `Part 1` | `Part 1` |

#### Clips without a scene

Applies to `Clips` · Only when `-sc:*` · Prefix `NO-SCENE_`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | *(none)* | `Wide` | `NO-SCENE_Wide` |
| Clip | `13A` | `OTS` | `OTS` |

`-sc:*` means "has no Scene". To fill in the Scene itself, list the empty Scene rows with `st:empty` in [Search](/user-guide/search).

#### One camera in the browser

Applies to `Clips` · Only when `cm:Alexa in:browser` · Prefix `ALX_`

| Row | Camera Name | Current Name | New Name |
|-----|-------------|--------------|----------|
| Clip in the browser | `Alexa` | `Wide` | `ALX_Wide` |
| Clip in the browser | `Venice` | `Wide` | `Wide` |

`cm:` is the clip's Camera Name, its own or else its media file's.

#### Multicam angles

Only when `kd:angle` · Prefix `Cam␣`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Multicam angle | `A` | `Cam A` |
| Multicam angle | `B` | `Cam B` |
| Multicam clip | `Interview` | `Interview` |

`kd:angle` finds the angles of a multicam clip, listed under Multicam. Only the angle's name changes; clips still pick their angle the same way.

#### Camera Angle inside a multicam clip

Only when `kd:camera angle in:multicam` · Prefix `Boy-`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Camera Angle · Cam 1 · Interview › A | `A` | `Boy-A` |
| Camera Angle · Cam 1 (browser clip) | `A` | `A` |

Final Cut Pro copies each angle's name into the Camera Angle of the clips inside it. Those copies are separate from the browser clips they came from; `in:multicam` finds them. Leave out `in:multicam` to change both.

#### Empty Reel fields

Show empty Info fields with `st:empty` in [Search](/user-guide/search).

Applies to `Metadata` · Only when `kd:reel st:empty` · Prefix `TBD`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Reel (empty) | *(empty)* | `TBD` |
| Reel | `A001` | `A001` |
| Scene (empty) | *(empty)* | *(empty)* |

A Metadata row's name is the field's value, so this fills the empty Reel fields with a placeholder.

!!! guide "[Using Prefix](/in-action/using-prefix/)"
