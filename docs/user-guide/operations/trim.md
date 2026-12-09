---
title: "Trim"
icon: octicons/mirror-24
---
# Trim

![Trim](/assets/rp-operations-03.png)
/// caption
Trim
///

Trim removes part of a name. Choose a **Trim type** on the card; the controls below it change to match.

!!! info "Info"
    A new Trim card starts on **Crop** <span class="md-badge">Default</span>. Reset restores defaults for the **current** type.

!!! guide "[Using Trim](/in-action/using-trim.md/)"

<hr>

## Trim Type

![Trim Type](/assets/rp-operations-03-1.png)
/// caption
Trim Type
///

| Type | Purpose |
|------|---------|
| [Crop](#crop) | Cut at the first place a piece of text is found |
| [Spaces](#spaces) | Strip spaces from the ends or everywhere |
| [Character Range](#character-range) | Remove a span of characters by position |
| [First & Last Character](#first-last-character) | Drop a count of characters from the start, end, or both |
| [Custom Characters](#custom-characters) | Strip a set of characters you specify |

### Crop

Crop looks for the **Text** in the name and cuts relative to the **first** place it is found. Matching is literal (not a regular expression) and ignores letter case unless you turn **Case sensitive** on.

| Position | Keeps |
|------|--------|
| **Before** | Everything in front of the text. The text and everything after it are removed. <span class="md-badge">Default</span> |
| **After** | Everything up to and including the text. What follows is removed. |

#### Before the match

Suppose the Current Name is `Interview_BACKUP_v3`. Choose **Crop**, set **Text** to `_BACKUP`, and leave **Position** on **Before**. Everything from `_BACKUP` onwards is removed, so the New Name is `Interview`.

The cut uses the first match only. If the Current Name is `Take_FINAL_v2` and **Text** is `_` with **Position** **Before**, the New Name is `Take`.

!!! info "Info"
    Crop always uses the **first** occurrence of the text, unlike [Find & Replace](/user-guide/operations/find-replace), which can also use the last or every occurrence. For a trailing segment, try **After** with a unique anchor or use **Character Range**.

#### After the match

Suppose the Current Name is `Interview_BACKUP_v3`. Choose **Crop**, set **Text** to `_BACKUP`, and set **Position** to **After**. The match and everything before it are kept, so the New Name is `Interview_BACKUP`.

If the Current Name is `Take_FINAL_v2`, **Text** is `_`, and **Position** is **After**, the New Name is `Take_`.

!!! info "Info"
    **After** keeps the matched text and everything before it, then drops the rest — so `Take_` can end with a delimiter. **Before** is the usual choice for stripping a suffix from the match onwards.

#### Text not found

Suppose the Current Name is `Scene12`. Choose **Crop**, set **Text** to `x`, and leave **Position** on **Before**. The text is not in the name, so nothing is cut and the New Name stays `Scene12`.

!!! info "Info"
    The cut never lands inside a character. If the text is missing, or the field is empty, the name is unchanged. Only letter case can be ignored — `e` never matches `é`.

### Spaces

| Position | Effect |
|----------|--------|
| **First** | Remove leading spaces |
| **Last** | Remove trailing spaces |
| **Both** | Remove leading and trailing spaces <span class="md-badge">Default</span> |
| **All** | Remove every space, including in the middle |

Spaces and Custom Characters also run **per line** on multi-line captions and notes (line breaks stay). The ends of the whole name are trimmed first when Position is not All. Tabs, returns, and other whitespace count as spaces for this type.

#### Ends only

Suppose the Current Name is `  Wide Shot  ` (spaces at both ends). Choose **Spaces** and leave **Position** on Both. Only the ends are cleaned, so the New Name is `Wide Shot`.

Spaces in the middle are kept. For a Current Name of `  A  B  `, Position Both yields `A  B`.

!!! info "Info"
    **Spaces** runs per line on multi-line captions and notes; line breaks stay. Tabs and other whitespace count as spaces for this type.

#### Everywhere

Suppose the Current Name is `  Wide Shot  `. Choose **Spaces** and set **Position** to All. Every space is removed, so the New Name is `WideShot`.

The same setting turns `Marker 1` into `Marker1`, and `Take 1 - Final_v2.mov` into `Take1-Final_v2.mov` (hyphens and underscores stay).

!!! info "Info"
    Position **All** is aggressive on titles that rely on spaces — pair with [Prefix](/user-guide/operations/prefix) or a later [Find & Replace](/user-guide/operations/find-replace) if you only wanted to tidy ends.

### Character Range

Removes the characters from **From** through **To**, both included. Positions run from **-250** to **250**.

- `1` is the first character (`0` also means the first).
- Positive numbers count forward from the start.
- Negative numbers count from the end (`-1` is the last character).

The arrows move one character and stop at the ends. Typing a number can switch ends. A range wholly outside the name removes nothing.

!!! info "Info"
    Always check the New Name preview when From and To count from different ends — some combinations remove nothing. On a short name, a range such as `3` to `-2` can leave the name unchanged rather than cutting the wrong half.

#### From the start

Suppose the Current Name is `ABCDEF`. Choose **Character Range**, set **From** to `1` and **To** to `2`. The first two characters are removed, so the New Name is `CDEF`.

For a Current Name of `XX_Wide_YY`, From `1` and To `3` remove `XX_`, so the New Name is `Wide_YY`.

!!! info "Info"
    **From** and **To** are inclusive. Position `1` is the first character; `-1` is the last. Always confirm the New Name preview when mixing positive and negative ends.

#### From the end

Suppose the Current Name is `ABCDEF`. Choose **Character Range**, set **From** to `-2` and **To** to `-1`. The last two characters are removed, so the New Name is `ABCD`.

!!! info "Info"
    Dropping fixed counts from the end is often faster with **First & Last Character** **Last** — Character Range helps when the cut is not “N from an end”.

#### Outside or empty range

Suppose the Current Name is `ABC`. Choose **Character Range** with **From** `3` and **To** `-2`. On this short name the mixed ends do not form a removable span, so the New Name stays `ABC`.

If the Current Name is `AB` and you set From `8` and To `11`, the range lies wholly outside the name, so nothing is removed. Always confirm the New Name column before you Apply.

### First & Last Character

Removes a **count** of characters from the start, the end, or both.

| Position | Effect |
|----------|--------|
| **First** | Drop N characters from the start <span class="md-badge">Default</span> |
| **Last** | Drop N characters from the end |
| **Both** | Drop N from the start and N from the end |

Each emoji or letter counts as one character. **Count** runs from `1` to `250`.

#### Drop from the start

Suppose the Current Name is `xxWideShotyy`. Choose **First & Last Character**, set **Count** to `2`, and leave **Position** on First. The first two characters are dropped, so the New Name is `WideShotyy`.

For a Current Name of `Scene 01` with Count `2` and Position First, the New Name is `ene 01`.

!!! info "Info"
    Emoji and combining marks count as one character each — same rules as **Character Range**.

#### Drop from the end

Suppose the Current Name is `xxWideShotyy`. Choose **First & Last Character**, set **Count** to `2`, and set **Position** to Last. The last two characters are dropped, so the New Name is `xxWideShot`.

Emoji count as one character. For a Current Name of `Take 🎬` with Count `1` and Position Last, the New Name is `Take ` (the trailing space remains).

#### Drop from both ends

Suppose the Current Name is `xxWideShotyy`. Choose **First & Last Character**, set **Count** to `2`, and set **Position** to Both. Two characters leave each end, so the New Name is `WideShot`.

!!! info "Info"
    **Both** removes **Count** from the start and again from the end — not “everything between two indices”. To peel only the front, as in `__Wide__TEMP` → `Wide__TEMP`, use **First** (see the **Only when** example in this page’s filtering section).

### Custom Characters

Provide a character set (empty means space) and choose where to strip those characters: First, Last, Both <span class="md-badge">Default</span>, or All.

#### Ends of a set

Suppose the Current Name is `__Wide__Shot__`. Choose **Custom Characters**, set **Custom Characters** to `_`, and leave **Position** on Both. Underscores only leave the ends, so the New Name is `Wide__Shot`.

For a Current Name of `roll__-` with character set `_-` and Position Last, trailing underscores and hyphens are stripped, so the New Name is `roll`. For `..Take..` with `.` and Position Both, the New Name is `Take`.

#### Everywhere in the set

Suppose the Current Name is `__Wide__Shot__`. Choose **Custom Characters**, set **Custom Characters** to `_`, and set **Position** to All. Every underscore is removed, so the New Name is `WideShot`.

The same idea turns `***Cue***` with `*` and All into `Cue`, and `A_B-C__D` with `_-` and All into `ABCD`.

!!! info "Info"
    Characters in the set are stripped one at a time per position rule — **All** on `_-` removes every underscore and hyphen, not “runs” as a unit.

#### Empty set means space

Suppose the Current Name is `  Title  `. Choose **Custom Characters**, leave **Custom Characters** empty (which means space), and leave **Position** on Both. Leading and trailing spaces are removed, so the New Name is `Title`.

!!! info "Info"
    An empty character set means space — similar to **Spaces** **Both**, but Custom Characters also lets **All** or a mixed set such as `_-`.

## Applies to and Only when

Trim obeys the same **Applies to** and **Only when** rules as other name cards. Examples below use different Trim types and Search short codes.

### Crop with Only when: temp-style marker names

Suppose a To Do marker is named `Pickup__TEMP` and a Chapter marker is `Pickup__FINAL`. Choose **Crop**, set **Text** to `__`, set **Position** to **Before**, set **Only when** to `nm:temp|tmp mk:todo`, and leave **Applies to** on All Items. Only the To Do row whose name matches the temp query is cropped to `Pickup`; the Chapter marker is unchanged.

!!! info "Info"
    [Only when](/user-guide/operations/#only-when) combines with `mk:` and `nm:` — saved operations keep these filters; use [Search](/user-guide/search) only while editing the list.

### Spaces with Applies to: captions

Suppose caption text blocks show `  Hello  ` and a clip is named `  Wide  `. Tick **Captions** under **Applies to**, choose **Spaces**, set **Position** to Both, and leave **Only when** empty. Caption ends are trimmed; the clip name keeps its leading and trailing spaces because the card does not apply to clips.

!!! info "Info"
    [Applies to](/user-guide/operations/#applies-to) **Captions** edits caption name fields only — clip names beside them in the same selection are untouched.

### Character Range with Only when: one clip’s markers

Suppose markers on clip `Nature_Broll` include `XX_Wide` and markers elsewhere include `XX_CU`. Choose **Character Range**, set **From** to `1` and **To** to `3`, set **Only when** to `cl:Nature kd:marker`, and tick **Marker Names** under **Applies to**. Matching markers lose their first three characters (`Wide`); other kinds and markers on other clips pass through.

!!! info "Info"
    `cl:` matches the clip name on that row — useful when the same marker label appears on many clips.

### First & Last Character with Only when: names containing TEMP

Suppose some rows are named `__Wide__TEMP` and others `__Wide__FINAL`. Choose **First & Last Character**, set **Count** to `2`, set **Position** to First, and set **Only when** to `nm:temp|tmp`. Matching rows drop their first two characters (`__Wide__TEMP` becomes `Wide__TEMP`); rows whose Current Name does not match the temp query are left alone. With **Position** Both, `__Wide__TEMP` would also lose `MP` from the end and become `Wide__TE`.

!!! info "Info"
    `nm:temp|tmp` filters rows before trim runs — `Wide__FINAL` never enters this card even if it shares the same underscores as a temp row.

### Custom Characters with Applies to and Only when

Suppose markers on the timeline include `**TODO**_Fix` (To Do) and `**DONE**_Fix` (Completed), plus a Chapter marker `**CH**_Open`. Tick **Marker Names** under **Applies to**, set **Only when** to `-mk:chapter`, choose **Custom Characters**, set **Custom Characters** to `*`, and set **Position** to All. Non-Chapter markers lose asterisks (`TODO_Fix`, `DONE_Fix`); Chapter markers stay in scope for **Applies to** but fail **Only when**, so they keep their asterisks.

!!! info "Info"
    A leading `-` on a code excludes that match (`-mk:chapter`). [Marker Type](/user-guide/operations/marker-type) has no **Applies to** — Trim still needs **Marker Names** ticked for marker rows.

### Crop with Only when: reel and take

Suppose clips on reel `A001` include `A001_T1_Wide` (Take `1`) and `A001_T2_Wide` (Take `2`). Choose **Crop**, set **Text** to `_`, set **Position** to **Before**, set **Only when** to `re:A001 tk:1`, and tick **Clips** under **Applies to**. Only the Take `1` clip on that reel is cropped before the first underscore; Take `2` and clips on other reels pass through.

!!! info "Info"
    **Before** the first `_` on `A001_T1_Wide` yields `A001` — combine with another card ([Prefix](/user-guide/operations/prefix), [Rename To](/user-guide/operations/rename-to)) if you needed `Wide` instead of the reel token.

!!! guide "[Operations](/user-guide/operations)"
