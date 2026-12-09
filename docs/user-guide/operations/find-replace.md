---
title: "Find & Replace"
icon: octicons/compose-24
---
# Find & Replace

![Find & Replace](/assets/rp-operations-01.png)
/// caption
Find & Replace
///

Find a piece of text in the current name and replace it. The replacement field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Find** | The text to look for |
| **Replace** | What to put instead — text and optional [Metadata Tags](/user-guide/metadata-tags) |
| **Occurrence** | First, Last, or All <span class="md-badge">Default</span> |
| **Case sensitive** | Off <span class="md-badge">Default</span>. When on, `Take` will not match `take` |
| **Match case** | Off <span class="md-badge">Default</span>. When on, each match keeps its letter case in the replacement — `Cat` → `Dog`, `CAT` → `DOG`. Dimmed while Case sensitive is on |

## How it runs in the stack

Find & Replace sees the name produced by the cards above it. `Name` inside the replacement is that same in-progress name — useful when you want to wrap or reshape what you just found.

!!! guide "[Using Find & Replace](/in-action/using-find-replace.md/)"

<hr>

## Examples

### Simple swap

Suppose the Current Name is `Scene12_Wide_TEMP`. Set **Find** to `TEMP`, **Replace** to `FINAL`, and leave **Occurrence** on All. The New Name becomes `Scene12_Wide_FINAL`.

!!! info "Info"
    **Occurrence** All is the default — every copy of the Find text is replaced. For a single edit in a long name, switch to First or Last instead of stacking multiple cards.

### First match only

Suppose the Current Name is `take_take_take`. Set **Find** to `take`, **Replace** to `Take`, **Occurrence** to First, and leave **Case sensitive** off. Only the first match changes, so the New Name is `Take_take_take`.

!!! info "Info"
    First/Last run in left-to-right order — First hits the earliest match; Last hits the rightmost. Use Last for trailing take numbers (`Wide_T1_T2` → change only the final `_T2`).

### Last match only

Suppose the Current Name is `A_B_A`. Set **Find** to `A`, **Replace** to `X`, and **Occurrence** to Last. Only the last `A` changes, so the New Name is `A_B_X`.

### Case sensitive leaves other case alone

Suppose the Current Name is `AAA`. Set **Find** to `a`, **Replace** to `b`, **Occurrence** to All, and turn **Case sensitive** on. Nothing matches, so the New Name stays `AAA`.

!!! info "Info"
    With **Case sensitive** on, **Match case** is dimmed — replacements use **Replace** text as typed. Leave Case sensitive off when you want Find to match `cat`, `Cat`, and `CAT` in one pass.

### Delete a prefix by leaving Replace empty

Suppose the Current Name is `Testing001`. Set **Find** to `Testing`, clear **Replace** so it is empty, and leave **Occurrence** on All. The matched text is removed, so the New Name is `001`.

!!! info "Info"
    An empty **Replace** deletes matched text. If every match is removed and nothing remains, the New Name is empty and the row shows as a problem until you fix the card or skip the row. For “cut at delimiter”, [Trim](/user-guide/operations/trim) **Crop** can be simpler.

### Literal punctuation

Find & Replace matches literal text — it is not a regular expression. Suppose the Current Name is `a.b.c`. Set **Find** to `.` (a full stop) and **Replace** to `-`, with **Occurrence** All. Every full stop is swapped, so the New Name is `a-b-c`.

!!! info "Info"
    Find & Replace is literal text, not a pattern. A dot always means a full stop; for captures and `$1`, use [Regular Expression](/user-guide/operations/regular-expression).

### Replacement with a tag

Suppose the Current Name is `TEMP` and that row’s Clip Name is `A001_C002`. Set **Find** to `TEMP` and insert the `Clip Name` Metadata Tag into **Replace**. The New Name becomes `A001_C002`.

!!! info "Info"
    Tags in **Replace** resolve when Find matches. If Find is not in the name, the row is unchanged and a missing tag in **Replace** does not matter — see [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

### Match case

Suppose the Current Name is `Cat and CAT and cat`. Set **Find** to `cat`, **Replace** to `dog`, **Occurrence** to All, leave **Case sensitive** off, and turn **Match case** on. Each match keeps the letter case of what it replaced, so the New Name is `Dog and DOG and dog`.

Match case only runs while Case sensitive is off. If you turn **Case sensitive** on instead, a name such as `Cat cat` becomes `Cat dog`, and Match case stays dimmed.

!!! info "Info"
    **Match case** copies the letter case of each match into the replacement text (`Cat` → `Dog`, not `DOG`). It applies per match when **Occurrence** is All.

### No match

Suppose the Current Name is `Testing`. Set **Find** to `Sky` and **Replace** to `Sea`. Find text is not in the name, so the card leaves the row alone and the New Name stays `Testing`.

!!! info "Info"
    If Find text is not in the name, the card does nothing for that row. Missing tags in **Replace** only matter when Find would have matched — see [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

### Wrap the current name

To wrap or reshape a name after other cards, put Find & Replace **above** them in the stack, or set **Replace** to the `Name` Metadata Tag after a Find that matches the whole name. For rebuilding the whole name from tags, [Rename To](/user-guide/operations/rename-to) is often clearer.

!!! info "Info"
    The `Name` tag in **Replace** is the in-progress name from cards above this one — handy for wrapping after [Prefix](/user-guide/operations/prefix) or [Change Case](/user-guide/operations/change-case). Put this card **below** cards whose output you want in Find/Replace.

### Applies to: captions only

Suppose several caption rows are named `Hello_TEMP` and marker rows are named `TEMP_fix`. Tick **Captions** under **Applies to**, set **Find** to `TEMP`, **Replace** to `FINAL`, and leave **Occurrence** on All. Caption New Names become `Hello_FINAL`; marker names stay `TEMP_fix` because the card does not apply to them.

!!! info "Info"
    [Applies to](/user-guide/operations/#applies-to) limits which **kinds** of row see the card. On a caption with several lines, Find & Replace works on the whole text, so it finds a match on any line.

### Only when: chapter markers in one scene

Suppose marker rows include `Cloud – intro` (Chapter) and `Cloud – fix` (To Do) in project `Scene 13`. Leave **Applies to** on All Items, set **Only when** to `mk:chapter pj:Scene 13`, set **Find** to `Cloud`, **Replace** to `Sky`, and leave **Occurrence** on All. Only Chapter markers in that project are renamed (for example `Sky – intro`). The To Do marker and rows in other projects pass through unchanged.

!!! info "Info"
    [Only when](/user-guide/operations/#only-when) filters rows before the card runs; combine codes with spaces (`mk:chapter pj:Scene 13`). Same idea in [Search](/user-guide/search) to narrow the list — saved operations keep **Only when** but not Search.

### Only when: names that look like temps

Suppose clip and marker rows mix `Wide_TEMP`, `Wide_FINAL`, and `Broll_temp_01`. Set **Only when** to `nm:temp|tmp`, **Find** to `temp`, **Replace** to `final`, leave **Case sensitive** off, turn **Match case** on, and set **Occurrence** to All. Rows that match the temp name query are updated, each in its own letter case (`Wide_TEMP` → `Wide_FINAL`, `Broll_temp_01` → `Broll_final_01`). Without Match case, both would get `final` as typed (`Wide_final`). `Wide_FINAL` does not match **Only when**, so this card never runs on it.

!!! info "Info"
    `nm:temp|tmp` matches Current Names containing `temp` or `tmp` (pipe = OR), in any letter case. Keep **Case sensitive** off so **Find** also matches `TEMP` and `temp` inside the name.

### Applies to clips with Only when: has a scene

Suppose browser clips include `A001_C002_NoScene` and `A001_C003_13A`, and marker rows sit on those clips. Tick **Clips** under **Applies to**, set **Only when** to `sc:*`, set **Find** to `_`, **Replace** to `-`, and set **Occurrence** to All. Only clip rows with a Scene value are touched; clips with an empty Scene pass through. Marker names are never edited by this card.

!!! info "Info"
    `sc:*` means “has any Scene value”. For empty Scene rows use `-sc:*` on **Only when** instead of **Applies to** alone.

### Only when: camera angle and event

Suppose clips in event `Day 03` include `Wide` on Camera Angle `A` and `Wide` on Camera Angle `B`. Tick **Clips** under **Applies to**, set **Only when** to `ev:Day 03 an:A`, set **Find** to `Wide`, **Replace** to `Wide_CamA`, and leave **Occurrence** on All. Only matching clips in that event and angle are renamed; the same Current Name on angle `B` or in another event is unchanged.

!!! info "Info"
    When the same Current Name appears on many rows, **Only when** is how you target metadata (`ev:`, `an:`, `tk:`) without renaming everything called `Wide`.

### Only when: Info Notes containing pickup

Suppose marker and Metadata rows share Current Names such as `Cue`, but only some have Info Notes text that includes `pickup`. Leave **Applies to** on All Items, set **Only when** to `nt:pickup`, set **Find** to `Cue`, **Replace** to `Pickup cue`, and leave **Occurrence** on First. Only rows whose Notes match the query are renamed; identical names without that Notes text pass through.

!!! info "Info"
    `nt:` searches the clip's **Info Notes** (from Final Cut Pro's Info inspector), not marker notes and not the name. A marker or Metadata row answers with the Notes of the clip it belongs to. Two rows named `Cue` can behave differently when their clips' Notes differ — **Only when** cannot be replaced by the same Find text alone.

!!! guide "[Operations](/user-guide/operations)"
