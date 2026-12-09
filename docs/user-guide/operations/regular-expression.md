---
title: "Regular Expression"
icon: octicons/codescan-24
---
# Regular Expression

![Regular Expression](/assets/rp-operations-02.png)
/// caption
Regular Expression
///

Match names with a regular expression and rewrite the match. Captures use `$1`, `$2`, and so on — not `\1`.

## Parameters

| Field | What it does |
|-------|----------------|
| **Pattern** | The regular expression |
| **Replace with** | Replacement text; `$1` inserts the first capture group |
| **Case sensitive** | Off <span class="md-badge">Default</span>. When off, matching ignores letter case |

`^` and `$` match at each line of a caption or note, as in a text editor.

!!! info "Info"
    Regular Expression does not read [Metadata Tags](/user-guide/metadata-tags). For tag-driven full renames use [Rename To](/user-guide/operations/rename-to); for a simple literal swap use [Find & Replace](/user-guide/operations/find-replace).

!!! guide "[Using Regular Expression](/in-action/using-regular-expression.md/)"

<hr>

## Examples

### Strip a trailing take number

Suppose the Current Name is `WideShot_Take03`. Set **Pattern** to `_Take\d+$` and leave **Replace with** empty. The trailing take number is removed, so the New Name is `WideShot`.

!!! info "Info"
    `$` anchors to the end of each line in multi-line captions. An empty **Replace with** deletes the match — same effect as Find & Replace with an empty **Replace**, but pattern-based.

### Swap two parts

Suppose the Current Name is `Scene12_Wide`. Set **Pattern** to `^(Scene\d+)_(.+)$` and **Replace with** to `$2-$1`. The two captured parts swap places, so the New Name is `Wide-Scene12`.

!!! info "Info"
    Use `$1`, `$2` in **Replace with** — not `\1`. Parentheses in **Pattern** create capture groups in order from the left.

### Capture a middle number

Suppose the Current Name is `Clip_12_Final`. Set **Pattern** to `Clip_(\d+)` and **Replace with** to `Shot_$1`. The captured digits are reused, so the New Name is `Shot_12_Final`.

!!! info "Info"
    This pattern replaces one match span while leaving the rest of the name (`_Final`) in place — for rewrites on every number in the string, see the `$0` example below.

### Normalise spaced takes

Suppose the Current Name is `CU take 7`. Set **Pattern** to `take\s*(\d+)`, **Replace with** to `Take_$1`, and leave **Case sensitive** off. The spaced take becomes a fixed form, so the New Name is `CU Take_7`.

!!! info "Info"
    `\s` matches spaces, tabs, and line breaks. With **Case sensitive** off, `take` also matches `Take` and `TAKE` in the pattern.

### Case sensitive miss

Suppose the Current Name is `Clip`. Set **Pattern** to `clip`, **Replace with** to `Shot`, and turn **Case sensitive** on. The pattern does not match, so the New Name stays `Clip`. With **Case sensitive** off, the same Pattern and Replacement yield `Shot`.

!!! info "Info"
    No match leaves the name unchanged — unlike an invalid pattern, which marks affected rows as problems and stops later cards for those rows.

### Keep only the clip roll prefix

Suppose the Current Name is `A001_C002_Misc_Notes`. Set **Pattern** to `^(A\d+_C\d+).*$` and **Replace with** to `$1`. Everything after the roll prefix is dropped, so the New Name is `A001_C002`.

!!! info "Info"
    `^` … `$` on a short roll code is clearer than [Trim](/user-guide/operations/trim) **Character Range** when the tail length varies.

### Wrap every number with `$0`

Suppose the Current Name is `Take 12 v3`. Set **Pattern** to `\d+` and **Replace with** to `[$0]`. Every full match is wrapped in brackets, so the New Name is `Take [12] v[3]`.

!!! info "Info"
    `$0` is the entire match, not a capture group. Literal brackets in **Replace with** are fine — only `$` plus a digit is special.

### After a Prefix in the stack

Suppose the Current Name is `Clip`. Put a Prefix card with `A_` above Regular Expression so the name becomes `A_Clip` first. Then set **Pattern** to `^A_` and **Replace with** to `B_`. The New Name becomes `B_Clip`.

!!! info "Info"
    This card runs on the name from cards above it — same stack rule as [Prefix](/user-guide/operations/prefix) and [Find & Replace](/user-guide/operations/find-replace).

### Empty pattern

Suppose the Current Name is `Testing`. Leave **Pattern** empty and set **Replace with** to `Sky`. An empty pattern does nothing, so the New Name stays `Testing`.

!!! info "Info"
    An invalid pattern (for example an unclosed `(`) marks every row the card reaches with **Invalid regular expression**, and those rows keep their names until you fix it.

### Applies to: marker names on one roll

Suppose markers on roll `A001_C002` include `Take03_notes` and `Take04_notes`, and captions on the same timeline are named `Take03_ITT`. Tick **Marker Names** under **Applies to**, set **Only when** to `cl:A001_C002`, set **Pattern** to `_notes$`, and leave **Replace with** empty. Marker New Names lose the suffix (`Take03`, `Take04`); caption rows are out of scope for this card.

!!! info "Info"
    Combine [Applies to](/user-guide/operations/#applies-to) (`Marker Names`) with `cl:` on **Only when** when captions on the same clip should keep their names.

### Only when: completed markers only

Suppose markers include `Fix audio` (Completed) and `Fix colour` (To Do). Leave **Applies to** on All Items, set **Only when** to `mk:completed kd:marker`, set **Pattern** to `^Fix\s+`, and **Replace with** to `Done: `. Only Completed markers match; the To Do name stays `Fix colour`.

!!! info "Info"
    `mk:completed` filters by marker type metadata — not by words in the name. Tighten the list in [Search](/user-guide/search) first, then set the same codes on **Only when**.

### Only when: strip scene prefix from dialogue roles

Suppose role-tagged captions use names such as `13A_Dialogue_01` and `13A_Narration_01`. Set **Only when** to `rl:dialogue sc:13A`, set **Pattern** to `^13A_`, **Replace with** to empty, and leave **Case sensitive** off. Matching dialogue caption rows become `Dialogue_01`; narration rows and captions outside Scene `13A` are unchanged.

!!! info "Info"
    For caption prefixes, **Only when** (`rl:`, `sc:`) often beats a broader pattern — narration lines keep `13A_` even when they share the same scene code in the name.

### Applies to captions with Only when: English ITT

Tick **Captions** under **Applies to**, set **Only when** to `lg:english cf:itt`, set **Pattern** to ` {2,}` (a space, then `{2,}`), and set **Replace with** to a single space. Runs of two or more spaces in matching English ITT captions become one; markers, clips, SRT captions, and other languages pass through this card.

!!! info "Info"
    Use ` {2,}` rather than `\s+`: `\s` also matches line breaks, so it would join a caption's lines into one (and a caption with several text blocks would then be a problem). Locked captions that cannot be renamed are skipped, as with any card.

### Only when: camera name and take

Tick **Clips** under **Applies to**, set **Only when** to `cm:Alexa tk:2`, set **Pattern** to `_+$`, and leave **Replace with** empty. Trailing underscores are stripped only on Alexa Take `2` clips; other cameras and takes keep their Current Names.

!!! info "Info"
    `_+$` needs regex — [Trim](/user-guide/operations/trim) **Custom Characters** on `_` is the non-regex alternative when every trailing underscore should go.

### Only when: current-name-only query

Leave **Applies to** on All Items, set **Only when** to `cn:TEMP`, set **Pattern** to `TEMP`, and **Replace with** to `FINAL`. **Only when** reads each row as it is before the cards run, so rows whose Current Name has `TEMP` match. Rows that only show `TEMP` in New Name, because an earlier card added it, do not.

!!! info "Info"
    In **Only when**, `cn:`, `nm:`, and `nn:` all read the **Current Name** (the name as opened, plus any earlier Apply), never the preview. In the list [Search](/user-guide/search), `nm:` and `nn:` also look at the New Name column.

!!! guide "[Operations](/user-guide/operations)"
