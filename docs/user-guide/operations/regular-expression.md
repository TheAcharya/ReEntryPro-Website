---
title: "Regular Expression"
icon: octicons/codescan-24
---
# Regular Expression

![Regular Expression](/assets/rp-operations-02.png)
/// caption
Regular Expression
///

Find part of the name with a pattern and rewrite it. Use this when the text you want to change varies, such as any take number, or when you need to move parts of the name around.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Pattern](#pattern) | The regular expression to find. Every match is replaced; an empty pattern does nothing |
| [Replace with](#replace-with) | What goes in place of each match; empty deletes it |
| [Case sensitive](#case-sensitive) | Whether letter case must match. Off <span class="md-badge">Default</span> |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Pattern

The regular expression to find. Every match in the name is replaced. An empty pattern does nothing.

!!! info "Info"
    `^` and `$` match at the start and end of each line, so on a caption or note with several lines they work line by line, as in a text editor.

!!! warning "Warning"
    A pattern that is not valid, such as an unclosed `(`, marks every row the card reaches with the problem Invalid regular expression. Those rows keep their names, and the cards below do not run on them, until the pattern is fixed.

### Replace with

The text to put in place of each match. Leave it empty to delete the match.

| Write | Inserts |
|-------|---------|
| `$1`, `$2`, … | The text the first, second, … group in brackets captured |
| `$0` | The whole match |
| `\$` | A dollar sign |
| `\\` | A backslash |
| anything else | Itself, as typed |

!!! info "Info"
    Captures are `$1`, not `\1`. Replace with does not take [Metadata Tags](/user-guide/metadata-tags); to build a name from tags, use [Rename To](/user-guide/operations/rename-to).

### Case sensitive

Off <span class="md-badge">Default</span>. When off, the pattern `take` also matches `Take` and `TAKE`. When on, letter case must match.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Remove a trailing take number

Pattern `_Take\d+$` · Replace with empty

| Current Name | New Name |
|--------------|----------|
| `WideShot_Take03` | `WideShot` |

`\d+` is one or more digits, and `$` is the end of the name.

#### Tidy a spaced take

Pattern `take\s*(\d+)` · Replace with `Take_$1`

| Current Name | New Name |
|--------------|----------|
| `CU take 7` | `CU Take_7` |

`\s*` allows any number of spaces, and `$1` puts the captured number back.

#### Wrap every number

Pattern `\d+` · Replace with `[$0]`

| Current Name | New Name |
|--------------|----------|
| `Take 12 v3` | `Take [12] v[3]` |

`$0` is the whole match. Brackets in Replace with are ordinary characters; only `$` and `\` are special.

### Captures

#### Reuse a captured number

Pattern `Clip_(\d+)` · Replace with `Shot_$1`

| Current Name | New Name |
|--------------|----------|
| `Clip_12_Final` | `Shot_12_Final` |

Only the matched part changes; `_Final` stays.

#### Swap two parts

Pattern `^(Scene\d+)_(.+)$` · Replace with `$2-$1`

| Current Name | New Name |
|--------------|----------|
| `Scene12_Wide` | `Wide-Scene12` |

Groups are numbered from the left, so `$1` is the scene and `$2` is the rest.

#### Keep only the camera roll

Pattern `^(A\d+_C\d+).*$` · Replace with `$1`

| Current Name | New Name |
|--------------|----------|
| `A001_C002_Misc_Notes` | `A001_C002` |

Everything after the roll is dropped, however long it is.

### Letter case

#### Case sensitive

Pattern `clip` · Replace with `Shot`

| Case sensitive | Current Name | New Name |
|----------------|--------------|----------|
| Off | `Clip` | `Shot` |
| On | `Clip` | `Clip` |

With `Case sensitive` on, `clip` does not match `Clip`.

### Edge cases

#### Empty pattern

Pattern empty · Replace with `Sky`

| Current Name | New Name |
|--------------|----------|
| `Testing` | `Testing` |

An empty pattern matches nothing, so the name is unchanged.

#### Invalid pattern

Pattern `(` · Replace with `x`

| Current Name | New Name |
|--------------|----------|
| `Testing` | `Testing` · Invalid regular expression |

The row keeps its name and shows the problem until the pattern is fixed.

### In the stack

#### After a Prefix

Card 1, [Prefix](/user-guide/operations/prefix): Prefix `A_` · Card 2, Regular Expression: Pattern `^A_` · Replace with `B_`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `Clip` | `A_Clip` | `B_Clip` |

This card works on the name the cards above it left.

### With Applies to and Only when

#### Marker names on one clip

Applies to `Marker Names` · Only when `cl:A001_C002` · Pattern `_notes$` · Replace with empty

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker on A001_C002 | `Take03_notes` | `Take03` |
| Caption | `Take03_ITT` | `Take03_ITT` |

`cl:` matches the clip a marker sits on.

#### Completed markers only

Only when `mk:completed` · Pattern `^Fix\s+` · Replace with `Done: `

| Row | Current Name | New Name |
|-----|--------------|----------|
| Completed marker | `Fix audio` | `Done: audio` |
| To Do marker | `Fix colour` | `Fix colour` |

`mk:` filters by marker type, not by words in the name.

#### Dialogue captions in one scene

Only when `rl:dialogue sc:13A` · Pattern `^13A_` · Replace with empty

| Row | Current Name | New Name |
|-----|--------------|----------|
| Dialogue caption, Scene 13A | `13A_Dialogue_01` | `Dialogue_01` |
| Narration caption, Scene 13A | `13A_Narration_01` | `13A_Narration_01` |

`rl:` filters by role and `sc:` by the Scene Info field.

#### Extra spaces in English ITT captions

Applies to `Captions` · Only when `lg:english cf:itt` · Pattern ` {2,}` (a space, then `{2,}`) · Replace with a single space

| Row | Current Name | New Name |
|-----|--------------|----------|
| English ITT caption | `Hello   there` | `Hello there` |
| French SRT caption | `Bonjour   là` | `Bonjour   là` |

!!! info "Info"
    Use ` {2,}` rather than `\s+`. `\s` also matches line breaks, so it would join a caption's lines into one, and a caption with several text blocks would then show a problem.

#### One camera's takes

Applies to `Clips` · Only when `cm:Alexa tk:2` · Pattern `_+$` · Replace with empty

| Row | Camera Name, Take | Current Name | New Name |
|-----|-------------------|--------------|----------|
| Clip | `Alexa`, `2` | `Wide__` | `Wide` |
| Clip | `Alexa`, `1` | `Wide__` | `Wide__` |

`_+$` removes any run of underscores at the end. Without a pattern, [Trim](/user-guide/operations/trim) Custom Characters does the same.

#### Only when reads the name before the cards run

Only when `cn:TEMP` · Pattern `TEMP` · Replace with `FINAL`

| Current Name | New Name |
|--------------|----------|
| `Wide_TEMP` | `Wide_FINAL` |

!!! info "Info"
    In Only when, `cn:`, `nm:`, and `nn:` all read the Current Name (the name as opened, plus anything applied since), never the preview. A row that only shows `TEMP` because an earlier card added it does not match. In the list [Search](/user-guide/search), `nm:` and `nn:` also look at the New Name column.

<hr>

## Ready-made patterns

Copy a Pattern and its Replace with into the card, then check the New Name column before you Apply. Each pattern was checked in ReEntry Pro with `Case sensitive` off, unless it says otherwise.

### Remove

#### A version number at the end

```text title="Pattern"
[_\s-]*v\d+$
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Wide_v2` | `Wide` |
| `Wide v12` | `Wide` |

#### Text in brackets

```text title="Pattern"
\s*[\(\[][^\)\]]*[\)\]]
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Interview (copy)` | `Interview` |
| `Wide [B] take` | `Wide take` |

#### Numbering at the start

```text title="Pattern"
^\d+[\s._-]*
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `01 - Wide` | `Wide` |

#### A file extension

```text title="Pattern"
\.[A-Za-z0-9]{2,4}$
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Take1.mov` | `Take1` |

#### Separators at the end

```text title="Pattern"
[\s_.-]+$
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Wide__␣` | `Wide` |

#### A repeated word

```text title="Pattern"
\b(\w+)(\s+\1\b)+
```

```text title="Replace with"
$1
```

| Current Name | New Name |
|--------------|----------|
| `Wide wide shot` | `Wide shot` |

### Tidy

#### Runs of spaces

```text title="Pattern"
[ ]{2,}
```

Type a single space in Replace with.

| Current Name | New Name |
|--------------|----------|
| `Wide␣␣␣Shot` | `Wide Shot` |

#### Underscores, hyphens, and full stops to spaces

```text title="Pattern"
[_.\-]+
```

Type a single space in Replace with.

| Current Name | New Name |
|--------------|----------|
| `A001_C002-wide.v2` | `A001 C002 wide v2` |

#### Pad single digits to two

```text title="Pattern"
(?<!\d)(\d)(?!\d)
```

```text title="Replace with"
0$1
```

| Current Name | New Name |
|--------------|----------|
| `Take 7` | `Take 07` |
| `Take 12` | `Take 12` |

### Keep

#### The camera roll

```text title="Pattern"
^([A-Z]\d{3}_C\d{3}).*$
```

```text title="Replace with"
$1
```

| Current Name | New Name |
|--------------|----------|
| `A001_C002_Misc` | `A001_C002` |

#### The first word

```text title="Pattern"
^(\S+).*$
```

```text title="Replace with"
$1
```

| Current Name | New Name |
|--------------|----------|
| `Wide shot take 2` | `Wide` |

#### Only the digits

```text title="Pattern"
\D+
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Take 12 v3` | `123` |

### Rearrange

#### A trailing number to the front

```text title="Pattern"
^(.*?)[\s_-]*(\d+)$
```

```text title="Replace with"
$2 $1
```

| Current Name | New Name |
|--------------|----------|
| `Wide 03` | `03 Wide` |

#### Surname, first name

```text title="Pattern"
^([^,]+),\s*(.+)$
```

```text title="Replace with"
$2 $1
```

| Current Name | New Name |
|--------------|----------|
| `Smith, Jane` | `Jane Smith` |

#### Scene and take codes in full

```text title="Pattern"
^Sc(\d+)_T(\d+)$
```

```text title="Replace with"
Scene $1 Take $2
```

| Current Name | New Name |
|--------------|----------|
| `Sc12_T3` | `Scene 12 Take 3` |

#### Split joined words

Turn `Case sensitive` on.

```text title="Pattern"
([a-z])([A-Z])
```

```text title="Replace with"
$1 $2
```

| Current Name | New Name |
|--------------|----------|
| `wideShotTwo` | `wide Shot Two` |

!!! warning "Warning"
    This pattern needs `Case sensitive` on. With it off, `[a-z]` also matches capitals, and `wideShotTwo` becomes `w id eS ho tT wo`.

### Dates and times

A date or time in a name is just digits and separators to a pattern, so these rearrange, tidy, or remove dates that are already there.

!!! info "Info"
    A pattern only moves and rewrites the characters already in the name: it cannot check that a date is real or turn `12` into `December`. To add a date, use the `Current Date` or `Import Date` [Metadata Tags](/user-guide/metadata-tags#date-and-time) in a Suffix, Prefix, or Rename To card.

#### Add hyphens to a date

```text title="Pattern"
(\d{4})(\d{2})(\d{2})
```

```text title="Replace with"
$1-$2-$3
```

| Current Name | New Name |
|--------------|----------|
| `Shoot_20261212` | `Shoot_2026-12-12` |

#### Year first to day first

```text title="Pattern"
(\d{4})-(\d{2})-(\d{2})
```

```text title="Replace with"
$3.$2.$1
```

| Current Name | New Name |
|--------------|----------|
| `Shoot_2026-12-12` | `Shoot_12.12.2026` |

#### Day first to year first

```text title="Pattern"
(\d{2})-(\d{2})-(\d{4})
```

```text title="Replace with"
$3-$2-$1
```

| Current Name | New Name |
|--------------|----------|
| `Shoot_12-12-2026` | `Shoot_2026-12-12` |

#### US date to year first

```text title="Pattern"
(\d{2})/(\d{2})/(\d{4})
```

```text title="Replace with"
$3-$1-$2
```

| Current Name | New Name |
|--------------|----------|
| `Interview 12/25/2026` | `Interview 2026-12-25` |

The month comes first in a US date, so `$1` is the month and `$2` the day.

#### A short year in full

```text title="Pattern"
_(\d{2})(\d{2})(\d{2})$
```

```text title="Replace with"
_20$1-$2-$3
```

| Current Name | New Name |
|--------------|----------|
| `Day1_261212` | `Day1_2026-12-12` |

This reads six digits at the end as year, month, and day, so use it only on names that end with a date.

#### A date and time stamp

```text title="Pattern"
(\d{4})(\d{2})(\d{2})T(\d{2})(\d{2})(\d{2})
```

```text title="Replace with"
$1-$2-$3 $4.$5.$6
```

| Current Name | New Name |
|--------------|----------|
| `Clip_20261212T143005` | `Clip_2026-12-12 14.30.05` |

#### A short date and time stamp

```text title="Pattern"
(\d{2})(\d{2})(\d{2})-(\d{2})(\d{2})(\d{2})
```

```text title="Replace with"
20$1-$2-$3 $4.$5.$6
```

| Current Name | New Name |
|--------------|----------|
| `Export - 261212-143005` | `Export - 2026-12-12 14.30.05` |

#### Remove a date

```text title="Pattern"
[_\s-]*\d{4}-?\d{2}-?\d{2}
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Interview_2026-12-12` | `Interview` |
| `Interview 20261212` | `Interview` |

#### Remove a time at the end

```text title="Pattern"
[_\s-]*\d{2}[.:-]?\d{2}[.:-]?\d{2}$
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Wide_14-30-05` | `Wide` |
| `Wide 143005` | `Wide` |

#### Keep only the date

```text title="Pattern"
^.*?(\d{4}-\d{2}-\d{2}).*$
```

```text title="Replace with"
$1
```

| Current Name | New Name |
|--------------|----------|
| `Wide_2026-12-12_v2` | `2026-12-12` |

#### Keep only the year

```text title="Pattern"
^.*?(\d{4})-\d{2}-\d{2}.*$
```

```text title="Replace with"
$1
```

| Current Name | New Name |
|--------------|----------|
| `Wide_2026-12-12_v2` | `2026` |

#### A date at the end to the front

```text title="Pattern"
^(.*?)[_\s-]*(\d{4}-\d{2}-\d{2})$
```

```text title="Replace with"
$2 $1
```

| Current Name | New Name |
|--------------|----------|
| `Interview_2026-12-12` | `2026-12-12 Interview` |

#### Date before time

```text title="Pattern"
(\d{2}\.\d{2}\.\d{2}) (\d{4}-\d{2}-\d{2})
```

```text title="Replace with"
$2 $1
```

| Current Name | New Name |
|--------------|----------|
| `14.30.05 2026-12-12` | `2026-12-12 14.30.05` |

#### Remove a timecode

```text title="Pattern"
\s*@?\d{2}:\d{2}:\d{2}[:;]\d{2}
```

Leave Replace with empty.

| Current Name | New Name |
|--------------|----------|
| `Reaction @01:02:15:08` | `Reaction` |

This removes a timecode added earlier with the `Timecode` tag, including a drop-frame timecode such as `01:02:15;08`.

#### A timecode without colons

```text title="Pattern"
(\d{2}):(\d{2}):(\d{2})[:;](\d{2})
```

```text title="Replace with"
$1$2$3$4
```

| Current Name | New Name |
|--------------|----------|
| `Hit 01:02:15:08` | `Hit 01021508` |
| `Hit 01:02:15;08` | `Hit 01021508` |

### Captions and notes

#### Start each line with a dash

```text title="Pattern"
^
```

Type a hyphen and a space in Replace with.

| Current Name | New Name |
|--------------|----------|
| `Line one` / `Line two` (two lines) | `- Line one` / `- Line two` |

`^` matches at the start of every line.

<hr>

## Ask an AI chat for a pattern

An AI chat such as ChatGPT, Claude, or Gemini can write a pattern from a few examples. Copy the prompt below, replace the example names with your own, and paste it into the chat. Then copy the answer into Pattern and Replace with.

```text title="Prompt"
I'm renaming items in ReEntry Pro, a Final Cut Pro renaming app. Its
Regular Expression card uses Apple's NSRegularExpression (ICU syntax).

How the card works:
- It has two fields: Pattern and Replace with.
- Every match in the name is replaced, not only the first.
- Matching ignores letter case, unless its Case sensitive switch is on.
  If the pattern depends on letter case, such as [a-z] versus [A-Z],
  tell me to turn Case sensitive on.
- ^ and $ match at the start and end of each line.
- In Replace with, $1, $2 insert capture groups and $0 the whole match.
  Write \$ for a dollar sign and \\ for a backslash. An empty Replace
  with deletes the match.
- Write the pattern without slashes around it and without flags such
  as /g or /i.

Here are some current names and the new names I want:

Wide_Take03 → Wide
CU_Take12 → CU
Interview → Interview

Reply with:
1. Pattern (in its own code block)
2. Replace with (in its own code block, or say it should be empty)
3. Whether Case sensitive should be on or off
4. Which of my names the pattern leaves unchanged, and why
```

Include a name that should not change, like `Interview` above, so the chat avoids a pattern that is too broad.

!!! warning "Warning"
    An AI chat can be wrong. Check the New Name column on several rows before you Apply. Nothing is written to a file until you Save or Send, and Apply can be undone with ++cmd+z++.

!!! info "Info"
    If the card shows Invalid regular expression, paste the pattern back into the chat with that message and ask it to fix the pattern for NSRegularExpression.

!!! guide "[Using Regular Expression](/in-action/using-regular-expression/)"
