---
title: "Metadata Tags"
icon: octicons/tag-24
---
# Metadata Tags

![Metadata Tags](/assets/rp-main-08.png)
/// caption
Metadata Tags
///

Metadata Tags put a row's own information into a new name, such as its clip, project, timecode, media file, or today's date. You mix them with ordinary text in these fields:

| Card | Field |
|------|-------|
| [Find & Replace](/user-guide/operations/find-replace) | Replace |
| [Suffix](/user-guide/operations/suffix) | Suffix |
| [Prefix](/user-guide/operations/prefix) | Prefix |
| [Rename To](/user-guide/operations/rename-to) | New name |
| [Number Sequence](/user-guide/operations/number-sequence) | Base name, when `Use original names` is off |

!!! info "Info"
    [Regular Expression](/user-guide/operations/regular-expression), [Trim](/user-guide/operations/trim), [Change Case](/user-guide/operations/change-case), [Marker Type](/user-guide/operations/marker-type), and [From List](/user-guide/operations/from-list) do not take tags. Put a card that does above or below them when you need tags in the stack.

## The tag field

![Metadata Tags](/assets/rp-main-09.gif)
/// caption
Metadata Tags
///

Each tag is a chip in the field.

- Press + to open the tag picker and insert a tag at the caret. Type in the picker to narrow it; ++return++ takes the first match. Tags are grouped, with the Info tags in the order of Final Cut Pro's Info inspector, and the date and media tags in the order of Final Cut Pro's Naming Presets.
- A chip deletes and moves as one character.
- ++return++ ends editing; ++tab++ moves on.
- Pasted line breaks become spaces.

![Tag field](/assets/rp-main-10.png)
/// caption
Tag field
///

!!! info "Info"
    Typed and pasted text is always literal. Typing `[MUSIC]` or `[Project]` gives exactly those characters; only a chip from + is a tag. There is nothing to escape.

## Available tags

### Name and place

| Tag | Value |
|-----|-------|
| `Name` | The name as the cards above this one left it |
| `Original Name` | The name when the file was opened, before any Apply |
| `Clip Name` | The clip a marker or note sits on, or a clip's own name |
| `Project` | The project the row is in |
| `Event` | The event the row is in |
| `Timecode` | When the row plays, as its project's timecode |

### Info

| Tag | Value |
|-----|-------|
| `Notes` | The clip's Notes Info field (not a marker's note) |
| `Reel` | The clip's Reel |
| `Scene` | The clip's Scene |
| `Take` | The clip's Take |
| `Camera Angle` | The clip's Camera Angle |
| `Camera Name` | The clip's Camera Name, usually from its media file |
| `ISO` | The camera's ISO, such as `800` |
| `White Balance` | The camera's white balance, such as `5600K` |

`ISO` and `White Balance` are only there when the camera recorded them.

### Markers, roles, and captions

| Tag | Value |
|-----|-------|
| `Marker Type` | Standard, To Do, Completed, or Chapter |
| `Marker Note` | A marker's note |
| `Marker Name` | A marker's name |
| `Role` | The main part of the first role, such as Dialogue |
| `Caption Language` | A caption's language, such as English |
| `Caption Format` | A caption's format: ITT, SRT, or CEA-608 |

### Date and time

| Tag | Value |
|-----|-------|
| `Current Date` | Today's date, such as `2026-12-13` |
| `Current Year` | This year, such as `2026` |
| `Current Month` | This month as two digits, such as `12` |
| `Current Day` | Today as two digits, such as `13` |
| `Current Time` | The time now, such as `14.30.05` |
| `Import Date` | When the media was imported into Final Cut Pro, such as `2026-11-02` |
| `Date Modified` | When Final Cut Pro last changed the project or clip |

Dates are always year, month, day, and times use full stops rather than colons, so a name still works as a file name. Use [Regular Expression](/user-guide/operations/regular-expression#dates-and-times) afterwards to rearrange them.

!!! info "Info"
    Final Cut Pro's Clip Date and Clip Time come from the media files themselves, which are not in the FCPXML, so ReEntry Pro has no tag for when a clip was shot. `Import Date` is the closest the file offers.

### Media

| Tag | Value |
|-----|-------|
| `File Name` | The media file's name, without its folder or extension, such as `A001_C002` |
| `Media Type` | Video with Audio, Video Only, Audio Only, Still Image, or Layered Graphic |
| `Duration` | How long the row is, as timecode, such as `00:00:10:00` |
| `Resolution` | Width and height in pixels, such as `1920x1080` |
| `Frame Rate` | Frames per second, such as `25` or `23.98` |
| `Timecode Format` | `DF` for drop frame, `NDF` for non-drop frame |
| `Audio Rate` | The audio sample rate, such as `48 kHz` |
| `Audio Channels` | How many audio channels, such as `2` |

!!! info "Info"
    `Name` changes as the cards above run. Every other tag reads the row's own information (as opened, plus anything applied since), never another row's preview.

### Which row has which value

Each row has the tags that make sense for its kind:

| Row | Has |
|-----|-----|
| Clip | `Clip Name` (its own name), its Info tags, and the `Marker Name`, `Marker Note`, and `Marker Type` of the earliest shown marker directly on it |
| Compound, multicam, or synchronised clip | The same as a clip |
| Multicam angle | `Clip Name` is its multicam clip's name |
| Marker name | `Marker Name` (its own name), `Marker Type`, its note's `Marker Note`, and the `Clip Name` and Info tags of the clip it sits on |
| Marker note | `Marker Note` (its own text), its marker's `Marker Name` and `Marker Type`, and its clip's tags |
| Project | `Project` (its own name), `Event`, and its `Duration`, `Resolution`, `Frame Rate`, `Timecode Format`, and `Date Modified` |
| Caption | `Caption Language`, `Caption Format`, and usually `Role` |
| Metadata row | `Clip Name` is the clip (or media file) the field belongs to |

Info tags (`Notes`, `Reel`, `Scene`, `Take`, `Camera Angle`, `Camera Name`) read the clip's own field, otherwise the field of the media it plays. Projects and captions have none.

Media and camera tags read the media file a clip plays, and a marker or note reads its clip's. A synchronised clip reads the clip it plays first. A compound or multicam clip plays a timeline rather than one file, so it has no `File Name`, `Audio Rate`, `ISO`, or `White Balance`.

The `Current` tags read your Mac's clock and give every row the same value.

!!! info "Info"
    A clip reads only a marker that Final Cut Pro shows: never a hidden marker, and never a marker inside another compound or multicam clip.

!!! info "Info"
    `Event` needs event information in the file. A project dragged straight out of Final Cut Pro often has none, so its rows show No Event. `File` → `Export XML` in Final Cut Pro usually includes the event.

## Missing tags

If any tag in a card has no value for a row, that card leaves the row unchanged, so you never get half a name such as `-Intro`. A short grey note under New Name says which tag, for example No Project. Other rows that have every tag still change.

!!! info "Info"
    Find & Replace only cares about a missing tag when its Find text is in the name. If Find would not match anyway, the row is simply unchanged.

!!! info "Info"
    A value with line breaks has them turned into spaces, and an empty value counts as missing.

!!! info "Info"
    When some rows lack a tag you need, set the card's [Only when](/user-guide/operations/#only-when) to that field with `*`, such as `pj:*` or `sc:*`, so the card only tries rows that have it.

## Examples

### Prefix and Suffix

#### Clip name before a marker's name

[Prefix](/user-guide/operations/prefix): Prefix the `Clip Name` tag, then `_`

| Row | Clip Name | Current Name | New Name |
|-----|-----------|--------------|----------|
| Marker | `A001_C004` | `Pickup` | `A001_C004_Pickup` |
| Clip | `A001_C004` | `A001_C004` | `A001_C004_A001_C004` |

On a clip row, `Clip Name` is the clip's own name, so it repeats. Set Applies to to `Marker Names` to avoid that.

#### Marker type and timecode

[Suffix](/user-guide/operations/suffix): Suffix `␣(`, `Marker Type`, `)␣@`, then `Timecode` (`␣` marks a space)

| Marker type | Plays at | Current Name | New Name |
|-------------|----------|--------------|----------|
| To Do | `01:02:15:08` | `Fix gate` | `Fix gate (To Do) @01:02:15:08` |

A row with no timecode, such as a browser clip, shows No Timecode and keeps its name. Set Only when to `in:timeline` to leave those rows out.

#### Role

[Suffix](/user-guide/operations/suffix): Suffix `␣—␣`, then `Role`

| Row | Role | Current Name | New Name |
|-----|------|--------------|----------|
| Caption | `dialogue` | `Hello` | `Hello — Dialogue` |
| Caption | *(none)* | `Intro` | `Intro` · No Role |

#### Today's date

[Suffix](/user-guide/operations/suffix): Suffix `_`, then `Current Date`

| Current Name | New Name |
|--------------|----------|
| `Rough Cut` | `Rough Cut_2026-12-13` |

#### Frame rate and resolution

[Suffix](/user-guide/operations/suffix): Suffix `␣(`, `Resolution`, `␣`, `Frame Rate`, `)`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Clip | `Interview` | `Interview (3840x2160 25)` |
| Compound clip | `Opening` | `Opening (1920x1080 25)` |

### Find & Replace

#### A tag as the replacement

Find `TEMP` · Replace the `Clip Name` tag

| Current Name | Clip Name | New Name |
|--------------|-----------|----------|
| `TEMP` | `A001_C002` | `A001_C002` |
| `Wide` | `A001_C003` | `Wide` |

The tag is only read where Find matches. Text and tags can be mixed, such as `FINAL_` then `Clip Name`.

### Rename To

#### Project, clip, and name

[Rename To](/user-guide/operations/rename-to): New name `Project`, `_`, `Clip Name`, `_`, `Name`

| Row | Project | Clip Name | Current Name | New Name |
|-----|---------|-----------|--------------|----------|
| Marker | `Scene_12` | `A001_C003` | `Pickup` | `Scene_12_A001_C003_Pickup` |
| Compound clip in the browser | *(none)* | `Comp` | `Comp` | `Comp` · No Project |

#### Original Name and Name

Card 1, [Change Case](/user-guide/operations/change-case): UPPERCASE · Card 2, [Rename To](/user-guide/operations/rename-to): New name `Original Name`, `␣(`, `Name`, `)`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `wide_shot` | `WIDE_SHOT` | `wide_shot (WIDE_SHOT)` |

`Original Name` is the name at open; `Name` follows the cards above.

#### File name back as the clip name

[Rename To](/user-guide/operations/rename-to): New name `File Name`

| Row | Media file | Current Name | New Name |
|-----|------------|--------------|----------|
| Clip | `A001_C002.mov` | `Interview Wide` | `A001_C002` |
| Compound clip | *(none)* | `Opening` | `Opening` · No File Name |

Set Applies to to `Clips` to leave compound and multicam clips out.

#### Media type and duration

[Rename To](/user-guide/operations/rename-to): New name `Name`, `␣[`, `Media Type`, `␣`, `Duration`, `]`

| Current Name | New Name |
|--------------|----------|
| `Score` | `Score [Audio Only 00:01:30:00]` |

#### Caption format and language

[Rename To](/user-guide/operations/rename-to): New name `Caption Format`, `-`, `Caption Language`, `:␣`, `Name`

| Row | Caption | Current Name | New Name |
|-----|---------|--------------|----------|
| Caption | ITT, English | `Hello there` | `ITT-English: Hello there` |

Set Applies to to `Captions` so other rows are not asked for caption tags.

#### A clip's first marker

[Rename To](/user-guide/operations/rename-to): New name `Clip Name`, `␣·␣`, `Marker Name`

| Row | First shown marker | Current Name | New Name |
|-----|--------------------|--------------|----------|
| Clip | `Beat 1` | `A001_C002` | `A001_C002 · Beat 1` |
| Clip | *(none)* | `A001_C003` | `A001_C003` · No Marker Name |

#### After Find & Replace

Card 1, [Find & Replace](/user-guide/operations/find-replace): Find `TEMP` · Replace `FINAL` · Card 2, [Rename To](/user-guide/operations/rename-to): New name `Clip Name`, `_`, `Name`

| Current Name | Clip Name | After card 1 | New Name |
|--------------|-----------|--------------|----------|
| `TEMP` | `A001_C003` | `FINAL` | `A001_C003_FINAL` |

`Name` picks up the result of the cards above; the other tags read the row's own information.

### Number Sequence

#### Project as the base name

[Number Sequence](/user-guide/operations/number-sequence): `Use original names` off · Base name the `Project` tag

| Project | Current Name | New Name |
|---------|--------------|----------|
| `Scene_12` | `Wide` | `Scene_12 01` |
| `Scene_12` | `OTS` | `Scene_12 02` |

A row without a project keeps its name but still takes a number. Set Only when to `pj:*` so only rows with a project are counted.

### Only when

#### Tags only on rows that have them

[Prefix](/user-guide/operations/prefix): Prefix `Scene`, then `_` · Only when `sc:*`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Marker | `13A` | `Pickup` | `13A_Pickup` |
| Marker | *(none)* | `Sting` | `Sting` |

The marker without a scene is not tried, so it shows no No Scene note. Search `sc:*` would hide that row from every card instead.

See also [Operations](/user-guide/operations), [Rename To](/user-guide/operations/rename-to), [Suffix](/user-guide/operations/suffix), and [Prefix](/user-guide/operations/prefix).
