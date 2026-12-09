---
title: "Search"
icon: octicons/search-24
---
# Search

![Search](/assets/rp-main-04.png)
/// caption
Search
///

The search field above the item list narrows which rows you see — and therefore which rows the [operation stack](/user-guide/operations) can rename. Press the `i` button in the field for a compact cheat sheet inside the app.

!!! info "Info"
    Only rows the search is currently showing can be renamed by Apply (alongside selection and the kind filter). Hidden rows keep their ticks for later.

!!! info "Info"
    Each card also has [Only when](/user-guide/operations/#only-when) — the same short-code syntax, but it only narrows that one card and never hides rows from the list. Search is not saved with an operation; Only when is.

## Free text

Type ordinary words to search across current or new name, kind, marker type, roles, project, and a caption's language and format.

- Every word must match.
- All words must match against the **same** name side — a word from the old name and a word from the new name do not add up.
- Matching ignores case, accents, and full-width letters. Letters and digits alone still match (`todo` finds `To Do`).
- A period is that character, not a wildcard. A free `*` is a literal asterisk — use `sc:*` (and similar) for “has any value”.

!!! info "Info"
    Free words never search Info fields (Reel, Scene, Take, and so on). Use the short codes below.

### Example — free text

Suppose you want every row that mentions both a wide shot and dialogue. Type `wide shot dialogue`. Rows whose searchable text includes all three words stay visible; everything else is hidden.

!!! info "Info"
    Free text is a quick pass when you do not need field precision. Prefer `rl:dialogue` and `nm:wide` when roles and names must not be confused with project titles or languages.

## Short codes

A short code is two letters and a colon. Codes can be typed in any case.

| Code | Searches | Example |
|------|----------|---------|
| `nm:` | Current or new name | `nm:Wide Shot` |
| `cn:` | Current name only | `cn:Scene 12` |
| `nn:` | New name only | `nn:Take 3` |
| `ev:` | Event | `ev:Day 03` |
| `pj:` | Project (for a project row, the event it is in) | `pj:Scene 13` |
| `cl:` | Clip — the clip a marker or note sits on, or a clip's own current name | `cl:A001_C002` |
| `in:` | Where the row lives: `timeline` or `browser` | `in:timeline` |
| `nt:` | Info Notes | `nt:pickup` |
| `re:` | Reel | `re:A001` |
| `sc:` | Scene | `sc:13A` |
| `tk:` | Take | `tk:1` |
| `an:` | Camera Angle | `an:A` |
| `cm:` | Camera Name | `cm:Alexa` |
| `kd:` | Kind | `kd:marker` |
| `mk:` | Marker type | `mk:todo` |
| `rl:` | Role (raw role text) | `rl:dialogue` |
| `lg:` | Caption language | `lg:english` |
| `cf:` | Caption format | `cf:srt` |
| `st:` | Status | `st:changed` |

!!! info "Info"
    `nm:` matches either column; `cn:` locks to Current Name; `nn:` locks to New Name. Use `nn:TEMP` when you want rows whose **preview** still contains `TEMP` after the stack runs.

### Multi-word values

A code keeps reading until the next code. You can also use quotes.

```text
pj:Scene 13
pj:"Scene 13"
```

!!! info "Info"
    Quotes are useful when a value looks like another code or starts with `-`. Without quotes, `pj:Scene 13` still works because the next token is not a short code.

### Combine filters

All clauses apply together (AND).

```text
kd:marker mk:todo rl:dialogue
```

!!! info "Info"
    AND is the default between codes. To OR two kinds, put them in one code with `|` — `kd:reel|scene` — not as two separate codes.

### OR (`|`)

Put `|` between values for OR within one code or free word.

```text
kd:reel|scene
sc:1A|1B
interview|broll
-mk:todo|chapter
```

Two separate codes are still AND, so `kd:reel kd:scene` lists nothing.

!!! info "Info"
    `-mk:todo|chapter` excludes To Do **or** Chapter (both types leave the list). For “not chapter”, prefer `-mk:chapter` so To Dos stay visible.

### Has any value (`*`)

A code with `*` alone means the field has any value. `-sc:*` means Scene is empty.

```text
sc:*
-sc:*
```

!!! info "Info"
    The same pattern works for other Info fields: `re:*`, `-re:*`, `tk:*`, `-nt:*`. Pair with `kd:clip` when you only want clip rows that have (or lack) that field.

### Exclude

Prefix a word or a code with `-` to hide matches. Quote a name that starts with `-`.

```text
-mk:completed
"-pickup"
```

!!! info "Info"
    Exclusion combines with the rest of the query. `kd:marker -mk:chapter` shows marker rows that are not Chapter markers — a common partner for [Only when](/user-guide/operations/#only-when) on name cards.

## Kind values (`kd:`)

| Value | Matches |
|-------|---------|
| `marker` | Marker Names and Marker Notes |
| `note` | Marker Notes |
| `project` | Projects |
| `clip` | Clips |
| `compound` | Compound Clips |
| `multicam` | Multicam |
| `sync` | Synchronized Clips |
| `caption` | Captions |
| `metadata` | Metadata (Info field rows) |
| `reel`, `scene`, `take`, `angle`, `camera`, `camera angle`, `camera name`, `notes` | That Info field only (whole words) |

Matching is from the start of a kind word, so `kd:clip` is Clips alone. Field words match whole, so `kd:note` stays Marker Notes and `kd:notes` is Info Notes.

!!! info "Info"
    With the Filter on Metadata, `kd:reel` keeps only Reel rows. `re:A001` lists every row whose clip is on reel A001 (the clip, its markers, and its Metadata rows).

### Example — kinds

Suppose you want Marker Notes only. Type `kd:note`. Marker Names, clips, and captions disappear from the list. For every marker-related row (names and notes), use `kd:marker` instead.

!!! info "Info"
    The toolbar kind filter (++cmd+1++–++cmd+9++) and `kd:` work together — both must allow a row. Prefer one clear filter when you can, so Apply does not surprise you.

## Marker type values (`mk:`)

| Value | Matches |
|-------|---------|
| `standard` | Standard markers |
| `chapter` | Chapter markers |
| `todo` | To Do markers |
| `completed` | Completed markers |

### Example — marker types

Suppose you are finishing to-dos. Type `mk:todo`. Only To Do markers remain. Add `pj:Scene 13` for `mk:todo pj:Scene 13` when only that project should stay visible.

!!! info "Info"
    `mk:` never matches clips or captions. For type changes without renaming, use [Marker Type](/user-guide/operations/marker-type) with the same codes in **Only when** so other cards can still see the full list.

## Timeline or browser (`in:`)

| Value | Matches |
|-------|---------|
| `timeline` | Anything inside a project |
| `browser` | Event clips, projects, and browser compound / multicam clips |

**Example:** `-in:timeline` hides every timeline copy and leaves browser items.

!!! info "Info"
    `cl:A001_C002` lists that clip and the markers / notes that sit on it — useful when you want one camera roll's annotations in one view.

### Example — timeline vs browser

Suppose Chapter markers exist both on the timeline and only in the browser. Type `mk:chapter in:timeline` to keep timeline Chapters. Type `mk:chapter in:browser` for browser-only Chapters.

!!! info "Info"
    The same Current Name can appear in both places. `in:` is how you rename one copy without touching the other when the name alone is not unique.

## Caption codes

| Code | Values |
|------|--------|
| `lg:` | Language code or name — `en`, `fr-FR`, `hi`, `english`, `french`, `hindi` (and native names). Match is from the start of a word, so `lg:en` is not French. |
| `cf:` | Format — `itt`, `srt`, `cea608` |

### Example — captions

Suppose you want English ITT captions only. Type `kd:caption lg:en cf:itt` (or `lg:english`). Add `rl:dialogue` when only dialogue roles should stay visible.

!!! info "Info"
    Locked captions with mixed styling stay in the list when they match Search, but operations that would change them show as problems. See [Captions](/user-guide/main-window/#captions).

## Status values (`st:`)

Status is **only** searched with `st:`. Free text never matches status words.

| Value | Meaning |
|-------|---------|
| `changed` | New name or marker type differs from the current applied name |
| `unchanged` | Preview matches the current name / type |
| `error` | The row is a problem (empty name, invalid regex, caption line count, and so on) |
| `applied` | Renamed or retyped since the file was opened |
| `hidden` | Markers outside the used part of their clip — listed **only** when you ask for `st:hidden` |
| `duplicate` | Preview would share a name with another project, compound clip, or multicam clip |
| `empty` | A Metadata field with no value — listed **only** when you ask for `st:empty` |

!!! info "Info"
    Without `st:hidden`, hidden markers stay out of the list, the kind counts, Number Sequence numbering, and Apply. See [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers).

!!! info "Info"
    Without `st:empty`, empty Metadata fields stay out of the list. See [Main Window › Metadata](/user-guide/main-window/#metadata).

### Example — status

Suppose you want to review only rows the stack would change. Type `st:changed`. For problem rows alone, type `st:error`. After an Apply earlier in the session, `st:applied` lists what you have already committed in the open document.

!!! info "Info"
    `st:empty` and `st:hidden` are opt-in listings — other status values filter among rows that are already visible. Search never limits what Save or Send write: they write every name you have applied. It only decides which rows the preview and Apply can touch.

## Practical recipes

| Goal | Try |
|------|-----|
| Only To Do markers in Scene 13 | `kd:marker mk:todo pj:Scene 13` |
| Clips whose new name still contains `TEMP` | `kd:clip nn:TEMP` |
| Current names that still say TEMP | `cn:TEMP` |
| Everything already applied | `st:applied` |
| Preview that would change | `st:changed` |
| Problem rows only | `st:error` |
| Browser compounds only | `kd:compound in:browser` |
| English ITT captions | `kd:caption lg:en cf:itt` |
| Dialogue captions on the timeline | `kd:caption rl:dialogue in:timeline` |
| Hide completed markers | `-mk:completed` |
| Markers that are not chapters | `kd:marker -mk:chapter` |
| Clips that have a Scene | `kd:clip sc:*` |
| Clips missing a Scene | `kd:clip -sc:*` |
| Empty Reel fields to fill | `kd:reel st:empty` |
| Reel or Scene Metadata rows | `kd:reel|scene` |
| One camera roll and its markers | `cl:A001_C002` |
| Alexa Take 2 clips | `kd:clip cm:Alexa tk:2` |
| Event Day 03, angle A | `ev:Day 03 an:A` |
| Notes mentioning pickup | `nt:pickup` |
| Duplicate project or compound names | `st:duplicate` |
| Hidden markers to inspect | `st:hidden` |

## Worked examples

### Narrow the workspace, then split cards

Suppose clip `Nature_Broll` has Chapter and To Do markers you want to treat differently in one Apply. Type `cl:Nature` in Search so only that clip and its markers remain. On one [Prefix](/user-guide/operations/prefix) card set **Only when** to `mk:chapter`; on another set **Only when** to `mk:todo`. Search hides everything else; Only when splits the work inside the visible set.

!!! info "Info"
    This is the usual pairing: Search for “what I am working on right now”, Only when for “what this saved card always does”. See [Operations › Only when](/user-guide/operations/#only-when).

### Find leftover TEMP in the preview

Suppose Find & Replace should have cleared every `TEMP`, but some clips still show it under New Name. Type `kd:clip nn:TEMP`. Only clips whose preview still contains `TEMP` stay listed so you can fix the stack.

!!! info "Info"
    `nn:` looks at New Name only. `cn:TEMP` still matches rows whose Current Name has `TEMP` even after the preview cleaned them. Use `nn:` when auditing what Apply would write; use `cn:` when auditing what is still on disk in the open document.

### Fill empty Metadata

Press ++cmd+9++ for Metadata (or leave All Items), then type `kd:reel st:empty`. Empty Reel rows appear. Use [Rename To](/user-guide/operations/rename-to) or [Prefix](/user-guide/operations/prefix) with **Applies to** Metadata and **Only when** `kd:reel st:empty` if you also keep other kinds selected.

!!! info "Info"
    Without `st:empty` in Search, those rows never appear — Only when alone cannot reach them. The same opt-in rule applies to `st:hidden` for out-of-range markers.

### Browser cleanup without timeline copies

Suppose browser clips and their timeline instances share names. Type `kd:clip in:browser` (or `-in:timeline`) before a rename so timeline copies stay untouched. Reverse with `in:timeline` when only timeline instances should change.

!!! info "Info"
    Selection still matters — Search only decides visibility. Deselect rows you must not Apply, or narrow further with **Applies to** on the card.

### Caption language pass

Type `kd:caption lg:english cf:srt`. Run [Change Case](/user-guide/operations/change-case) or [Regular Expression](/user-guide/operations/regular-expression) on the visible set. Other languages and formats stay hidden and therefore out of Apply for this pass.

!!! info "Info"
    Put lasting caption filters on the card as **Only when** (`lg:english cf:srt`) when you Save the operation — Search will not reload with the stack.

!!! guide "[Only when](/user-guide/operations/#only-when) · [Main Window](/user-guide/main-window) · [FAQ](/faq/#what-is-the-difference-between-search-and-only-when)"
