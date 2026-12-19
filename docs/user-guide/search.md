---
title: "Search"
icon: octicons/search-24
---
# Search

![Search](/assets/rp-main-03.png)
/// caption
Search
///

The search field above the item list narrows which rows you see, and therefore which rows the [operation stack](/user-guide/operations) can rename. Press the `i` button in the field for the same guide inside the app.

This page starts with plain words, then each short code in turn, then ways to combine them, and ends with recipes and common tasks.

!!! info "Info"
    Only rows the search is showing can be renamed by Apply, together with the selection and the kind filter. Rows it hides keep their ticks for later.

!!! info "Info"
    Each card also has [Only when](/user-guide/operations/#only-when), which uses the same syntax. Search decides which rows the whole stack can touch, and hides the rest; Only when decides which rows one card touches, hides nothing, and is saved with the operation.

<hr>

## Basics

### Type words

Type ordinary words to search the current or new name, the kind, a clip's media type, the marker type, roles, the project, and a caption's language and format. Every word must match.

| Search | Lists |
|--------|-------|
| `fix` | Every row with `fix` in its name, such as the marker `Fix colour` and its note |
| `colour dialogue` | Rows with both words, such as `Fix colour` on a dialogue clip |
| `todo` | To Do markers: the marker type counts as a word |
| `audio` | Audio-only clips, and video clips with audio: the media type counts as a word |

!!! info "Info"
    Matching ignores letter case, accents, and full-width letters, and letters and digits alone still match: `todo` finds `To Do`, and `to do` does too. A full stop is a full stop, not a wildcard.

### The words must match one name

All the words must be found with the same name, either the Current Name or the New Name.

| Current Name | New Name | Search | Listed? |
|--------------|----------|--------|---------|
| `Wide_TEMP` | `Wide_FINAL` | `wide final` | Yes: both words are in the New Name |
| `Wide_TEMP` | `Wide_FINAL` | `temp final` | No: `temp` is only in the Current Name, `final` only in the New Name |
| `Fix colour` | `Fix colour` | `fix intro` | No: `intro` is not in this row |

### Use a short code

A short code is two letters and a colon. It searches one field, so the result is more precise than a free word. Codes work in any letter case: `kd:clip` and `KD:CLIP` are the same.

| Code | Searches | Example |
|------|----------|---------|
| `nm:` | [Current or new name](#names) | `nm:Wide Shot` |
| `cn:` | [Current name](#names) | `cn:Scene 12` |
| `nn:` | [New name](#names) | `nn:Take 3` |
| `ev:` | [Event](#event) | `ev:Day 03` |
| `pj:` | [Project](#project) | `pj:Scene 13` |
| `cl:` | [Clip](#clip) | `cl:A001_C002` |
| `in:` | [Location](#location) | `in:timeline` |
| `nt:` | [Notes](#info-fields) | `nt:pickup` |
| `re:` | [Reel](#info-fields) | `re:A001` |
| `sc:` | [Scene](#info-fields) | `sc:13A` |
| `tk:` | [Take](#info-fields) | `tk:3` |
| `an:` | [Camera angle](#info-fields) | `an:Wide` |
| `cm:` | [Camera name](#info-fields) | `cm:Alexa` |
| `kd:` | [Kind](#kind) | `kd:marker` |
| `mk:` | [Marker type](#marker-type) | `mk:todo` |
| `rl:` | [Role](#role) | `rl:dialogue` |
| `lg:` | [Caption language](#caption-language-and-format) | `lg:english` |
| `cf:` | [Caption format](#caption-language-and-format) | `cf:srt` |
| `st:` | [Status](#status) | `st:changed` |

### Values with spaces

A code reads until the next code, so a value can have spaces. Quotes do the same.

```text
pj:Scene 13
pj:"Scene 13"
```

!!! info "Info"
    Because a code reads until the next code, put free words before codes. See also [Words before codes](#words-before-codes).

<hr>

## Names

```text title="Codes"
nm:
cn:
nn:
```

| Code | Searches |
|------|----------|
| `nm:` | The Current Name or the New Name |
| `cn:` | The Current Name only |
| `nn:` | The New Name only (the preview) |

Each finds the text anywhere in the name.

| Current Name | New Name | `nm:final` | `cn:final` | `nn:final` | `nn:temp` |
|--------------|----------|------------|------------|------------|-----------|
| `Wide_TEMP` | `Wide_FINAL` | Listed | Not listed | Listed | Not listed |

!!! info "Info"
    `nn:TEMP` finds rows whose preview still contains `TEMP`, which shows where a card missed. `cn:TEMP` finds rows whose name in the open document has `TEMP`, whatever the preview does.

<hr>

## Where a row is

### Event

```text title="Code"
ev:
```

The event the row is in.

| Search | Lists |
|--------|-------|
| `ev:Day 03` | Every row in the event Day 03: clips, projects, and everything inside them |

!!! info "Info"
    A project dragged straight out of Final Cut Pro often has no event in the file, so `ev:` finds nothing there. `File` → `Export XML` in Final Cut Pro usually includes it.

### Project

```text title="Code"
pj:
```

The project shown under the row's name. For a project row, it is the project's event.

| Search | Lists |
|--------|-------|
| `pj:Scene 13` | Everything inside the project Scene 13: markers, clips, captions |
| `kd:project pj:Day 03` | The projects in the event Day 03 |

### Clip

```text title="Code"
cl:
```

The clip a marker or note sits on, or a clip's own name. For a multicam angle, it is the multicam clip.

| Search | Lists |
|--------|-------|
| `cl:A001_C002` | The clip A001_C002, and every marker and note on it |
| `cl:A001` | Every clip whose name contains A001, and their markers |
| `cl:Interview` | A multicam clip called Interview, and its angles |

### Location

```text title="Code"
in:
```

| Value | Matches |
|-------|---------|
| `timeline` | Anything inside a project |
| `browser` | Event clips, projects, and compound and multicam clips in the browser |
| `multicam` | The Info fields of the clips inside a multicam clip's angles |

| Search | Lists |
|--------|-------|
| `in:timeline` | Only the copies on a project's timeline |
| `-in:timeline` | Everything except timeline copies |
| `in:browser` | Only browser items |
| `in:multicam` | Only the Info fields of the clips inside multicam angles |

!!! info "Info"
    The same name can be on a browser clip and its timeline copy; `in:` lets you rename one without the other. Compound and multicam clips are the exception: as in Final Cut Pro, each is one row, listed under `browser`, and renaming it renames every use. `in:multicam` rows are Final Cut Pro's own copies of the browser clips, inside each multicam angle. See also [Main Window › Metadata](/user-guide/main-window/#metadata).

<hr>

## Info fields

```text title="Codes"
nt:
re:
sc:
tk:
an:
cm:
```

A clip's fields from Final Cut Pro's Info inspector: its own value, otherwise the value of the media it plays. A marker or note has the fields of the clip it sits on, so `re:A001` also lists the markers on reel A001's clips.

| Code | Field | Matches |
|------|-------|---------|
| `nt:` | Notes | Text anywhere in the value |
| `re:` | Reel | Text anywhere in the value |
| `sc:` | Scene | A whole part of the value |
| `tk:` | Take | A whole part of the value |
| `an:` | Camera Angle | Text anywhere in the value |
| `cm:` | Camera Name | Text anywhere in the value |

### Text anywhere

| Search | Finds the value |
|--------|-----------------|
| `nt:pickup` | `pickup on Tuesday` |
| `re:A0` | `A001`, `A002` |
| `cm:alexa` | `Alexa` |
| `an:wide` | `Wide` |

### A whole part: Scene and Take

Scene and Take values are short, so `sc:` and `tk:` match a whole part rather than any text. Parts split at punctuation and spaces, and again where letters meet digits.

| Search | Finds | Does not find |
|--------|-------|---------------|
| `sc:5A` | `5A`, `5A/1` | `15A` |
| `sc:15A` | `15A` | `5A` |
| `sc:"5A/1"` | `5A/1` | `5A` |
| `tk:1` | `1`, `t1`, `Take 1` | `10`, `t10` |
| `tk:10` | `10`, `t10` | `1`, `t1` |

!!! info "Info"
    `an:` and `cm:` are Final Cut Pro's Camera Angle and Camera Name fields, never the name of a multicam clip's angle; angle names are `kd:angle`. Free words never search Info fields: short values such as `2` would match almost everything.

<hr>

## What a row is

### Kind

```text title="Code"
kd:
```

| Value | Matches |
|-------|---------|
| `marker` | Marker Names and Marker Notes |
| `marker name` | Marker Names only |
| `note` | Marker Notes |
| `project` | Projects |
| `clip` | Clips, whatever they play |
| `compound` | Compound Clips |
| `multicam` | Multicam clips and their angles |
| `angle` | Multicam angles only |
| `sync` | Synchronized Clips |
| `caption` | Captions |
| `metadata` | Metadata (Info field rows) |

A value matches the start of a kind word, so `kd:mark` is the same as `kd:marker`, and `kd:clip` is Clips alone.

#### Clips by media type

| Value | Matches |
|-------|---------|
| `video` | Video with audio, and video only |
| `av` | Video with audio |
| `videoonly` | Video only |
| `audio` | Audio only |
| `still` | Still images |
| `layered` or `psd` | Layered graphics (Photoshop files with several layers) |
| `image` | Still images and layered graphics |

| Search | Lists |
|--------|-------|
| `kd:audio` | Music, sound effects, and other audio-only clips |
| `kd:image` | Still images and layered graphics |
| `kd:clip -kd:audio` | Every clip except audio-only ones |

#### Metadata rows by field

`reel`, `scene`, `take`, `camera angle`, `camera`, `camera name`, `name`, `notes`. These words match whole.

| Search | Lists |
|--------|-------|
| `kd:scene` | Scene rows |
| `kd:camera angle` | Camera Angle rows |
| `kd:camera` | Camera Angle and Camera Name rows |
| `kd:notes` | Notes rows (the Info field) |
| `kd:note` | Marker Notes, not the Notes field |

!!! info "Info"
    `kd:angle` never finds Camera Angle rows, and `kd:camera angle` never finds multicam angles. With the toolbar Filter on Metadata, `kd:reel` keeps only the Reel rows.

### Marker type

```text title="Code"
mk:
```

| Value | Matches |
|-------|---------|
| `standard` | Standard markers |
| `todo` | To Do markers |
| `completed` | Completed markers |
| `chapter` | Chapter markers |

A value matches the start of the type, so `mk:to` finds To Do. `mk:` never matches clips or captions; to change a marker's type, use [Marker Type](/user-guide/operations/marker-type).

### Role

```text title="Code"
rl:
```

The role as Final Cut Pro writes it, such as `dialogue.Boom 1`. It finds text anywhere in the role.

| Search | Finds the role |
|--------|----------------|
| `rl:dialogue` | `dialogue`, `dialogue.Boom 1` |
| `rl:boom` | `dialogue.Boom 1` |

A clip has its own roles and those of its audio; a marker or note has the roles of the clip it sits on.

### Caption language and format

```text title="Codes"
lg:
cf:
```

| Code | Values |
|------|--------|
| `lg:` | A language code or name: `en`, `fr-FR`, `hi`, `english`, `french`, `hindi`, and native names. It matches the start of a word |
| `cf:` | `itt`, `srt`, `cea608` |

| Search | Lists |
|--------|-------|
| `lg:en` | English captions (not French: no word in French starts with `en`) |
| `lg:fr` | French captions, such as `fr-FR` |
| `cf:cea` | CEA-608 captions |
| `kd:caption lg:en cf:itt` | English ITT captions |

!!! info "Info"
    A caption with mixed styling stays in the list when it matches, but a card that would change it shows a problem. See also [Main Window › Captions](/user-guide/main-window/#captions).

<hr>

## Status

```text title="Code"
st:
```

Status is searched only with `st:`; free words never match it. A value matches the start of a status, so `st:chang` is `st:changed`.

| Value | Meaning |
|-------|---------|
| `changed` | The preview gives a new name or marker type |
| `unchanged` | The preview leaves the name and type as they are |
| `error` | The row is a problem (an empty name, an invalid pattern, a caption's line count, and so on) |
| `applied` | Renamed or retyped by an Apply since the file was opened |
| `duplicate` | The preview would give it the same name as another project in its event, compound clip, multicam clip, or angle of the same multicam clip. Only rows being renamed; see [Duplicate names](/user-guide/main-window/#duplicate-names) |
| `hidden` | Markers outside the used part of their clip, listed only when you ask for `st:hidden` |
| `empty` | A Metadata field with no value, listed only when you ask for `st:empty` |

| Search | Lists |
|--------|-------|
| `st:changed` | Rows the stack would change |
| `st:error` | Problem rows, which Apply skips |
| `st:applied` | Everything applied since the file was opened |
| `st:hidden` | Hidden markers, which are otherwise left out |
| `kd:reel st:empty` | Empty Reel fields, ready to fill in |

!!! info "Info"
    Without `st:hidden`, hidden markers stay out of the list, the kind counts, numbering, and Apply. Without `st:empty`, empty Metadata fields stay out of the list. See also [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers) and [Main Window › Metadata](/user-guide/main-window/#metadata).

!!! info "Info"
    Search never limits what Save or Send write: they write every name you have applied. It only decides which rows the preview and Apply can touch.

<hr>

## Combining

### Everything must match

Codes and words separated by spaces must all match.

```text
kd:marker mk:todo
kd:marker sc:5A mk:todo
kd:take st:empty -in:timeline
```

| Search | Lists |
|--------|-------|
| `kd:marker mk:todo` | To Do markers |
| `pj:Scene 13 mk:todo` | To Do markers in Scene 13 |
| `kd:caption lg:en cf:itt` | English ITT captions |

### Exclude

Put `-` before a word or a code to hide what it matches.

```text
-mk:completed
kd:marker -mk:chapter
-in:timeline
```

`kd:marker -mk:chapter` lists Standard, To Do, and Completed markers, and marker notes.

!!! info "Info"
    To find a name that starts with `-`, quote it: `"-pickup"` finds `-pickup`, while `-pickup` hides every row containing `pickup`.

### Either one

Put `|` between values for OR, within one code or one free word.

```text
kd:marker|caption
sc:5A|15A
interview|broll
-mk:todo|chapter
```

- `kd:marker|caption` lists markers and captions.
- `sc:5A|15A` lists either scene.
- `-mk:todo|chapter` hides To Do and Chapter markers. For "not chapter", use `-mk:chapter`.

!!! info "Info"
    OR works inside one code. Two separate codes must both match, so `kd:reel kd:scene` finds nothing; write `kd:reel|scene`. Spaces around `|` between free words are fine: `interview | broll`.

### Has a value

A code with `*` alone lists rows that have any value for it; with `-`, rows that have none.

```text
sc:*
-sc:*
kd:clip -sc:*
```

| Search | Lists |
|--------|-------|
| `sc:*` | Rows whose clip has a Scene |
| `kd:clip -sc:*` | Clips without a Scene |
| `-cl:*` | Rows with no clip: projects and captions |
| `-ev:*` | Rows with no event |

The same works for every Info field (`re:*`, `-tk:*`, `-nt:*`) and every other code.

!!! info "Info"
    A free `*` is a literal asterisk: `*` alone finds names that contain `*`. Inside quotes, `|` and `*` are literal too.

### Words before codes

A code reads until the next code, so a word typed after a code becomes part of its value.

| Search | Lists |
|--------|-------|
| `fix kd:marker` | Markers with `fix` in their name |
| `kd:marker fix` | Nothing: it looks for a kind called "marker fix" |
| `kd:"marker" fix` | Markers with `fix` in their name: the quotes end the value |

### A code with no value

A code with nothing after it, such as `sc:` on its own, is ignored. It never hides every row or shows every row by itself.

<hr>

## Search and the rest of the app

### With the Filter

The toolbar Filter picks the kind first, and the search narrows within it. Both must allow a row. With the Filter on Metadata, `kd:reel` keeps only the Reel rows.

### A field, or a clip's value

`kd:reel` lists Reel rows. `re:A001` lists every row whose clip is on reel A001: the clip, its markers, and its Metadata rows.

### Search or Only when

| | Search field | Only when |
|--|--------------|-----------|
| What you see | Only the rows it finds | Every row; nothing is hidden |
| Which cards | Every card: only visible rows are renamed | That one card |
| Saved with the operation | No | Yes |
| Hidden markers and empty fields | Lists them with `st:hidden` or `st:empty` | Cannot reach them unless Search lists them |

See also [Operations › Only when](/user-guide/operations/#only-when).

<hr>

## Practical recipes

### Markers

| Goal | Search |
|------|--------|
| To Do markers in one project | `kd:marker mk:todo pj:Scene 13` |
| Every marker except chapters | `kd:marker -mk:chapter` |
| Hide completed markers | `-mk:completed` |
| Markers on one clip | `kd:marker cl:A001_C002` |
| Markers on timelines only | `kd:marker in:timeline` |
| Hidden markers to inspect | `st:hidden` |

### Clips

| Goal | Search |
|------|--------|
| Audio-only clips | `kd:audio` |
| Still images and layered graphics | `kd:image` |
| Clips that have a Scene | `kd:clip sc:*` |
| Clips missing a Scene | `kd:clip -sc:*` |
| Alexa clips from take 2 | `kd:clip cm:Alexa tk:2` |
| Day 03, camera angle A | `ev:Day 03 an:A` |
| Browser clips only | `kd:clip in:browser` |
| Timeline copies of clips | `kd:clip in:timeline` |

### Multicam

| Goal | Search |
|------|--------|
| Multicam angles | `kd:angle` |
| Multicam clips without their angles | `kd:multicam -kd:angle` |
| One multicam clip's angles | `kd:angle cl:Interview` |
| Camera Angle of the clips inside multicam angles | `kd:camera angle in:multicam` |

### Metadata

| Goal | Search |
|------|--------|
| Empty Reel fields to fill | `kd:reel st:empty` |
| Every empty field | `st:empty` |
| Notes mentioning a pickup | `nt:pickup` |
| Everything on one reel | `re:A001` |

### Captions

| Goal | Search |
|------|--------|
| English ITT captions | `kd:caption lg:en cf:itt` |
| Dialogue captions on the timeline | `kd:caption rl:dialogue in:timeline` |
| CEA-608 captions | `cf:cea608` |

### Checking the preview

| Goal | Search |
|------|--------|
| Rows the preview would change | `st:changed` |
| Problem rows | `st:error` |
| Clips whose new name still says TEMP | `kd:clip nn:TEMP` |
| Current names that still say TEMP | `cn:TEMP` |
| Duplicate names the preview would create | `st:duplicate` |
| Everything applied so far | `st:applied` |

<hr>

## Common tasks

### Narrow the workspace, then split the cards

Clip `Broll_01` has Chapter and To Do markers that need different treatment in one Apply.

1. Type `cl:Broll_01` in Search, so only that clip and its markers remain.
2. Give one [Prefix](/user-guide/operations/prefix) card Only when `mk:chapter`, and another Only when `mk:todo`.

Search hides everything else; Only when splits the work inside what is left.

### Find leftover TEMP in the preview

Find & Replace should have cleared every `TEMP`, but some clips still show it under New Name. Type `kd:clip nn:TEMP`; only clips whose preview still contains `TEMP` stay listed, so you can fix the card.

### Fill empty Metadata

1. Press ++cmd+9++ for Metadata, or stay on All Items.
2. Type `kd:reel st:empty`. The empty Reel fields appear.
3. Fill them with [Rename To](/user-guide/operations/rename-to), [From List](/user-guide/operations/from-list), or by hand.

!!! info "Info"
    Without `st:empty` in Search, those rows never appear, so Only when alone cannot reach them.

### Rename the copies inside multicam clips

Final Cut Pro copies each angle's name into the Camera Angle of the clips inside that angle. To change those copies without touching the browser clips, type `kd:camera angle in:multicam` and run a [Prefix](/user-guide/operations/prefix) or [Rename To](/user-guide/operations/rename-to) card on the rows that remain.

### Browser clean-up without timeline copies

Browser clips and their timeline copies share names. Type `kd:clip in:browser` (or `-in:timeline`) so the timeline copies stay untouched; use `in:timeline` when only they should change.

!!! info "Info"
    Selection still matters: Search only decides what is visible. Untick rows you must not Apply, or narrow further with Applies to on the card.

### One caption language at a time

Type `kd:caption lg:english cf:srt` and run [Change Case](/user-guide/operations/change-case) or [Regular Expression](/user-guide/operations/regular-expression) on what remains. Other languages and formats stay hidden, and so out of this Apply.

!!! info "Info"
    To keep the filter with a saved operation, put it on the card's Only when (`lg:english cf:srt`) instead: Search is not saved with the stack.

See also [Operations › Only when](/user-guide/operations/#only-when), [Main Window](/user-guide/main-window), and [FAQ › Search and Only when](/faq/#what-is-the-difference-between-search-and-only-when).
