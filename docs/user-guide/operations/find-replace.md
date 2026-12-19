---
title: "Find & Replace"
icon: octicons/compose-24
---
# Find & Replace

![Find & Replace](/assets/rp-operations-01.png)
/// caption
Find & Replace
///

Find a piece of text in the name and replace it with something else. The text you find is matched literally, and the replacement can mix typed text with [Metadata Tags](/user-guide/metadata-tags).

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Find](#find) | The text to look for, exactly as typed |
| [Replace](#replace) | What goes in its place: text, tags, or nothing to delete it |
| [Occurrence](#occurrence) | Which matches are replaced: `First`, `Last`, or `All` <span class="md-badge">Default</span> |
| [Case sensitive](#case-sensitive) | Whether letter case must match. Off <span class="md-badge">Default</span> |
| [Match case](#match-case) | Gives each replacement the letter case of the text it replaces. Off <span class="md-badge">Default</span> |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Find

The text to look for in the name. It is matched exactly as typed: a full stop is a full stop, and brackets are brackets. If the text is not in the name, the card leaves the row as it is.

!!! info "Info"
    Find & Replace is not a pattern. For wildcards, captures, or "any number", use [Regular Expression](/user-guide/operations/regular-expression).

### Replace

What to put in place of each match. Type text, insert [Metadata Tags](/user-guide/metadata-tags) with the + button, or both. Leave it empty to delete the matched text.

!!! info "Info"
    A tag in Replace only matters when Find is in the name. If a tag has no value for a row (for example No Project), the row keeps its name and a grey note says why. See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

### Occurrence

Which matches are replaced.

| Option | Replaces |
|--------|----------|
| First | The first match, reading from the left |
| Last | The last match |
| All | Every match <span class="md-badge">Default</span> |

### Case sensitive

Off <span class="md-badge">Default</span>. When off, `take` also finds `Take` and `TAKE`. When on, only the exact letter case matches.

### Match case

Off <span class="md-badge">Default</span>. When on, each replacement copies the letter case of the text it replaces: replacing `cat` with `dog` turns `Cat` into `Dog` and `CAT` into `DOG`.

!!! info "Info"
    Match case only works while `Case sensitive` is off, because only then can one search find several letter cases. While `Case sensitive` is on, `Match case` is dimmed and the replacement is used exactly as typed.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Swap one word

Find `TEMP` · Replace `FINAL`

| Current Name | New Name |
|--------------|----------|
| `Scene12_Wide_TEMP` | `Scene12_Wide_FINAL` |

Every match is replaced, because Occurrence is `All`.

#### Delete text

Find `Testing` · Replace empty

| Current Name | New Name |
|--------------|----------|
| `Testing001` | `001` |

An empty Replace removes what Find matched.

#### Punctuation is literal

Find `.` · Replace `-`

| Current Name | New Name |
|--------------|----------|
| `a.b.c` | `a-b-c` |

The full stop is matched as a full stop, not as "any character".

### Occurrence

#### First match only

Find `take` · Replace `Take` · Occurrence `First`

| Current Name | New Name |
|--------------|----------|
| `take_take_take` | `Take_take_take` |

Only the leftmost match changes.

#### Last match only

Find `A` · Replace `X` · Occurrence `Last`

| Current Name | New Name |
|--------------|----------|
| `A_B_A` | `A_B_X` |

Only the rightmost match changes. This is handy for a trailing take number.

### Letter case

#### Case sensitive

Find `a` · Replace `b` · `Case sensitive` on

| Current Name | New Name |
|--------------|----------|
| `AAA` | `AAA` |

With `Case sensitive` on, lower-case `a` does not find upper-case `A`, so nothing changes.

#### Match case

Find `cat` · Replace `dog` · `Match case` on

| Current Name | New Name |
|--------------|----------|
| `Cat and CAT and cat` | `Dog and DOG and dog` |

Each match keeps its own letter case.

#### Match case with Case sensitive on

Find `cat` · Replace `dog` · `Case sensitive` on (`Match case` is dimmed)

| Current Name | New Name |
|--------------|----------|
| `Cat cat` | `Cat dog` |

Only the exact `cat` is found, and the replacement is used as typed.

### Tags

Tags come from the + button; each one is explained in [Metadata Tags](/user-guide/metadata-tags).

#### Replace with the clip's name

Find `TEMP` · Replace the `Clip Name` tag

| Current Name | Clip Name | New Name |
|--------------|-----------|----------|
| `TEMP` | `A001_C002` | `A001_C002` |

Each row uses its own clip's name.

### Edge cases

#### No match

Find `Sky` · Replace `Sea`

| Current Name | New Name |
|--------------|----------|
| `Testing` | `Testing` |

Find is not in the name, so the row is left alone.

#### Nothing left

Find `abc` · Replace empty

| Current Name | New Name |
|--------------|----------|
| `abc` | *(empty)* |

The whole name was removed. A name cannot be empty, so the row shows the problem Name cannot be empty and is skipped on Apply.

!!! info "Info"
    To cut a name at a delimiter rather than delete words, [Trim](/user-guide/operations/trim) Crop is often simpler.

### In the stack

#### After other cards

Cards run from top to bottom, and Find & Replace sees the name the cards above it left. To rebuild the whole name around that result, put [Rename To](/user-guide/operations/rename-to) below this card and use its `Name` tag.

!!! info "Info"
    `Name` in Replace is the in-progress name from the cards above, not the name in the file.

### With Applies to and Only when

#### Captions only

Applies to `Captions` · Find `TEMP` · Replace `FINAL`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Caption | `Hello_TEMP` | `Hello_FINAL` |
| Marker | `TEMP_fix` | `TEMP_fix` |

Markers are outside Applies to, so they keep their names. On a caption with several lines, the match can be on any line.

#### Chapter markers in one project

Only when `mk:chapter pj:Scene 13` · Find `Draft` · Replace `Final`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker in Scene 13 | `Draft – intro` | `Final – intro` |
| To Do marker in Scene 13 | `Draft – fix` | `Draft – fix` |

Codes separated by a space must all match.

#### Names that look like temps

Only when `nm:temp|tmp` · Find `temp` · Replace `final` · `Match case` on

| Current Name | New Name |
|--------------|----------|
| `Wide_TEMP` | `Wide_FINAL` |
| `Broll_temp_01` | `Broll_final_01` |
| `Wide_FINAL` | `Wide_FINAL` |

`|` means either. Without Match case, `Wide_TEMP` would become `Wide_final`.

#### Clips that have a scene

Applies to `Clips` · Only when `sc:*` · Find `_` · Replace `-`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | `13A` | `A001_C003` | `A001-C003` |
| Clip | *(none)* | `A001_C002` | `A001_C002` |

`sc:*` means "has any Scene". Use `-sc:*` for clips without one.

#### The same name on different camera angles

Applies to `Clips` · Only when `ev:Day 03 an:A` · Find `Wide` · Replace `Wide_CamA`

| Row | Camera Angle | Current Name | New Name |
|-----|--------------|--------------|----------|
| Clip in Day 03 | `A` | `Wide` | `Wide_CamA` |
| Clip in Day 03 | `B` | `Wide` | `Wide` |

Only when tells apart rows that share a name, using their Info fields.

#### Clips whose Notes mention a pickup

Only when `nt:pickup` · Find `Cue` · Replace `Pickup cue` · Occurrence `First`

| Row | Clip's Notes | Current Name | New Name |
|-----|--------------|--------------|----------|
| Marker | `pickup on Tuesday` | `Cue` | `Pickup cue` |
| Marker | *(none)* | `Cue` | `Cue` |

`nt:` reads the clip's Notes from Final Cut Pro's Info inspector, not a marker's note. A marker answers with the Notes of the clip it sits on.

!!! guide "[Using Find & Replace](/in-action/using-find-replace/)"
