---
title: "Trim"
icon: octicons/mirror-24
---
# Trim

![Trim](/assets/rp-operations-03.png)
/// caption
Trim
///

Remove part of the name: everything from a piece of text onwards, spaces, a range of characters, a number of characters from the ends, or a set of characters you choose.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Trim type](#trim-type) | What is removed: `Crop` <span class="md-badge">Default</span>, `Spaces`, `Character Range`, `First & Last Character`, or `Custom Characters`, each with its own fields |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Trim type

What Trim removes. The fields below it change to match the type you choose.

![Trim type](/assets/rp-operations-03-1.png)
/// caption
Trim type
///

| Type | Removes |
|------|---------|
| [Crop](#crop) | Everything after (or from) the first place a piece of text is found <span class="md-badge">Default</span> |
| [Spaces](#spaces) | Spaces at the ends, or everywhere |
| [Character Range](#character-range) | The characters between two positions |
| [First & Last Character](#first-last-character) | A number of characters from the start, the end, or both |
| [Custom Characters](#custom-characters) | The characters you list, at the ends or everywhere |

!!! info "Info"
    Reset puts back the defaults of the type that is chosen; it does not change the type.

#### Crop

Cuts the name at the first place the Text is found.

| Field | What it does |
|-------|--------------|
| Text | The text to cut at. Matched exactly as typed, not as a pattern |
| Case sensitive | Off <span class="md-badge">Default</span>. When off, `_backup` also finds `_BACKUP` |
| Position | Before <span class="md-badge">Default</span> keeps what is in front of the text and removes the text and everything after it. After keeps everything up to and including the text and removes the rest |

!!! info "Info"
    Crop always uses the first match. A name without the text, or an empty Text, is left alone. Only letter case can be ignored: `e` never matches `é`.

#### Spaces

Removes spaces. Tabs and other blank characters count as spaces.

| Position | Removes |
|----------|---------|
| First | Spaces at the start |
| Last | Spaces at the end |
| Both | Spaces at both ends <span class="md-badge">Default</span> |
| All | Every space, including those between words |

#### Character Range

Removes the characters from From through To, both included.

| Field | What it does |
|-------|--------------|
| From | The first character to remove. `1` <span class="md-badge">Default</span> |
| To | The last character to remove. `1` <span class="md-badge">Default</span> |

Positions run from `-250` to `250`. Positive numbers count from the start, so `1` is the first character (`0` also means the first). Negative numbers count from the end, so `-1` is the last character.

!!! info "Info"
    The arrows move one character at a time and stop at the ends; typing a number can move From past To, and the other end follows. A range that lies wholly outside the name removes nothing. When From and To count from different ends, check the New Name: on a short name they may not overlap, and nothing is removed.

#### First & Last Character

Removes a number of characters from the ends.

| Field | What it does |
|-------|--------------|
| Count | How many characters, from `1` to `250`. `1` <span class="md-badge">Default</span> |
| Position | First <span class="md-badge">Default</span> removes them from the start, Last from the end, Both from each end |

!!! info "Info"
    An emoji or an accented letter counts as one character. A count longer than the name removes all of it; the row then shows the problem Name cannot be empty.

#### Custom Characters

Removes the characters you list.

| Field | What it does |
|-------|--------------|
| Custom Characters | The characters to remove, typed together, such as `_-`. Empty means a space |
| Position | First, Last, Both <span class="md-badge">Default</span>, or All, as for Spaces |

Each character in the list is removed on its own; `_-` removes underscores and hyphens in any order.

!!! info "Info"
    On a caption or note with several lines, Spaces and Custom Characters work on each line and keep the line breaks. Crop, Character Range, and First & Last Character work on the whole text.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Crop

#### Before the text

Trim type `Crop` · Text `_BACKUP` · Position `Before`

| Current Name | New Name |
|--------------|----------|
| `Interview_BACKUP_v3` | `Interview` |

The text and everything after it are removed.

#### At the first match only

Trim type `Crop` · Text `_` · Position `Before`

| Current Name | New Name |
|--------------|----------|
| `Take_FINAL_v2` | `Take` |

The name is cut at the first underscore.

#### After the text

Trim type `Crop` · Text `_BACKUP` · Position `After`

| Current Name | New Name |
|--------------|----------|
| `Interview_BACKUP_v3` | `Interview_BACKUP` |
| `Take_FINAL_v2` (with Text `_`) | `Take_` |

The text is kept, so the name can end with it.

#### Text not found

Trim type `Crop` · Text `x` · Position `Before`

| Current Name | New Name |
|--------------|----------|
| `Scene12` | `Scene12` |

Nothing is cut when the text is not in the name.

### Spaces

#### Both ends

Trim type `Spaces` · Position `Both`

| Current Name | New Name |
|--------------|----------|
| `␣␣Wide Shot␣␣` | `Wide Shot` |
| `␣␣A␣␣B␣␣` | `A␣␣B` |

`␣` marks a space. Spaces between words are kept.

#### One end

Trim type `Spaces`

| Position | Current Name | New Name |
|----------|--------------|----------|
| First | `␣␣Wide␣␣` | `Wide␣␣` |
| Last | `␣␣Wide␣␣` | `␣␣Wide` |

#### Everywhere

Trim type `Spaces` · Position `All`

| Current Name | New Name |
|--------------|----------|
| `␣␣Wide Shot␣␣` | `WideShot` |
| `Take 1 - Final_v2.mov` | `Take1-Final_v2.mov` |

Hyphens and underscores stay; only spaces go.

!!! info "Info"
    All also joins words that rely on spaces. If you only meant to tidy the ends, use Both.

### Character Range

#### From the start

Trim type `Character Range` · From `1` · To `2`

| Current Name | New Name |
|--------------|----------|
| `ABCDEF` | `CDEF` |
| `XX_Wide_YY` (with To `3`) | `Wide_YY` |

#### In the middle

Trim type `Character Range` · From `2` · To `4`

| Current Name | New Name |
|--------------|----------|
| `ABCDEF` | `AEF` |

Characters 2, 3, and 4 are removed.

#### From the end

Trim type `Character Range` · From `-2` · To `-1`

| Current Name | New Name |
|--------------|----------|
| `ABCDEF` | `ABCD` |

The last two characters are removed.

#### Counting from both ends

Trim type `Character Range` · From `3` · To `-2`

| Current Name | New Name |
|--------------|----------|
| `ABCDEF` | `ABF` |
| `ABC` | `ABC` |

On `ABCDEF` the range is the third to the second-last character. On `ABC` the two ends do not overlap, so nothing is removed.

#### Outside the name

Trim type `Character Range` · From `8` · To `11`

| Current Name | New Name |
|--------------|----------|
| `AB` | `AB` |

The range is past the end of the name, so nothing is removed.

### First & Last Character

#### From the start

Trim type `First & Last Character` · Count `2` · Position `First`

| Current Name | New Name |
|--------------|----------|
| `xxWideShotyy` | `WideShotyy` |
| `Scene 01` | `ene 01` |

#### From the end

Trim type `First & Last Character` · Count `2` · Position `Last`

| Current Name | New Name |
|--------------|----------|
| `xxWideShotyy` | `xxWideShot` |
| `Take␣🎬` (with Count `1`) | `Take␣` |

The emoji counts as one character; the space before it stays.

#### From both ends

Trim type `First & Last Character` · Count `2` · Position `Both`

| Current Name | New Name |
|--------------|----------|
| `xxWideShotyy` | `WideShot` |

Two characters come off each end.

### Custom Characters

#### Both ends

Trim type `Custom Characters` · Custom Characters `_` · Position `Both`

| Current Name | New Name |
|--------------|----------|
| `__Wide__Shot__` | `Wide__Shot` |
| `..Take..` (with `.`) | `Take` |

#### One end, several characters

Trim type `Custom Characters` · Custom Characters `_-` · Position `Last`

| Current Name | New Name |
|--------------|----------|
| `roll__-` | `roll` |

Underscores and hyphens are removed from the end, in any order.

#### Everywhere

Trim type `Custom Characters` · Position `All`

| Custom Characters | Current Name | New Name |
|-------------------|--------------|----------|
| `_` | `__Wide__Shot__` | `WideShot` |
| `*` | `***Cue***` | `Cue` |
| `_-` | `A_B-C__D` | `ABCD` |

#### Empty means a space

Trim type `Custom Characters` · Custom Characters empty · Position `Both`

| Current Name | New Name |
|--------------|----------|
| `␣␣Title␣␣` | `Title` |

### With Applies to and Only when

#### Crop temp-style To Do markers

Only when `nm:temp|tmp mk:todo` · Trim type `Crop` · Text `__` · Position `Before`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Pickup__TEMP` | `Pickup` |
| Chapter marker | `Pickup__FINAL` | `Pickup__FINAL` |

#### Spaces on captions only

Applies to `Captions` · Trim type `Spaces` · Position `Both`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Caption | `␣␣Hello␣␣` | `Hello` |
| Clip | `␣␣Wide␣␣` | `␣␣Wide␣␣` |

Clips are outside Applies to, so they keep their spaces.

#### One clip's markers

Applies to `Marker Names` · Only when `cl:Broll_01` · Trim type `Character Range` · From `1` · To `3`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker on Broll_01 | `XX_Wide` | `Wide` |
| Marker on another clip | `XX_CU` | `XX_CU` |

`cl:` matches the clip a marker sits on.

#### Names containing TEMP

Only when `nm:temp|tmp` · Trim type `First & Last Character` · Count `2` · Position `First`

| Current Name | New Name |
|--------------|----------|
| `__Wide__TEMP` | `Wide__TEMP` |
| `__Wide__FINAL` | `__Wide__FINAL` |

With Position `Both`, `__Wide__TEMP` would also lose `MP` and become `Wide__TE`.

#### Every marker except chapters

Applies to `Marker Names` · Only when `-mk:chapter` · Trim type `Custom Characters` · Custom Characters `*` · Position `All`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `**TODO**_Fix` | `TODO_Fix` |
| Completed marker | `**DONE**_Fix` | `DONE_Fix` |
| Chapter marker | `**CH**_Open` | `**CH**_Open` |

A `-` before a code leaves out what it matches.

#### One reel and take

Applies to `Clips` · Only when `re:A001 tk:1` · Trim type `Crop` · Text `_` · Position `Before`

| Row | Take | Current Name | New Name |
|-----|------|--------------|----------|
| Clip on reel A001 | `1` | `A001_T1_Wide` | `A001` |
| Clip on reel A001 | `2` | `A001_T2_Wide` | `A001_T2_Wide` |

!!! guide "[Using Trim](/in-action/using-trim/)"
