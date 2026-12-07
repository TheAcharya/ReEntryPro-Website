---
title: "Search"
icon: octicons/search-24
---
# Search

The search field above the item list narrows which rows you see — and therefore which rows the [operation stack](/user-guide/operations) can rename. Press the `i` button in the field for a compact cheat sheet inside the app.

!!! info "Info"
    Only rows the search is currently showing can be renamed by Apply (alongside selection and the kind filter). Hidden rows keep their ticks for later.

## Free text

Type ordinary words to search across current or new name, kind, marker type, roles, project, and a caption's language and format.

- Every word must match.
- All words must match against the **same** name side — a word from the old name and a word from the new name do not add up.
- Matching ignores case, accents, and full-width letters. Letters and digits alone still match (`todo` finds `To Do`).
- A period or asterisk is that character, not a wildcard.

**Example:** `wide shot dialogue`

## Short codes

A short code is two letters and a colon. Codes can be typed in any case.

| Code | Searches | Example |
|------|----------|---------|
| `nm:` | Current or new name | `nm:Wide Shot` |
| `cn:` | Current name only | `cn:Scene 12` |
| `nn:` | New name only | `nn:Take 3` |
| `ev:` | Event | `ev:Day 03` |
| `pj:` | Project (for a project row, its own name) | `pj:Scene 13` |
| `cl:` | Clip — the clip a marker or note sits on, or a clip's own current name | `cl:A001_C002` |
| `in:` | Where the row lives: `timeline` or `browser` | `in:timeline` |
| `kd:` | Kind | `kd:marker` |
| `mk:` | Marker type | `mk:todo` |
| `rl:` | Role (raw role text) | `rl:dialogue` |
| `lg:` | Caption language | `lg:english` |
| `cf:` | Caption format | `cf:srt` |
| `st:` | Status | `st:changed` |

### Multi-word values

A code keeps reading until the next code. You can also use quotes.

```text
pj:Scene 13
pj:"Scene 13"
```

### Combine filters

All clauses apply together (AND).

```text
kd:marker mk:todo rl:dialogue
```

### Exclude

Prefix a word or a code with `-` to hide matches. Quote a name that starts with `-`.

```text
-mk:completed
"-pickup"
```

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

Matching is from the start of a kind word, so `kd:clip` is Clips alone.

## Marker type values (`mk:`)

| Value | Matches |
|-------|---------|
| `standard` | Standard markers |
| `chapter` | Chapter markers |
| `todo` | To Do markers |
| `completed` | Completed markers |

## Timeline or browser (`in:`)

| Value | Matches |
|-------|---------|
| `timeline` | Anything inside a project |
| `browser` | Event clips, projects, and browser compound / multicam clips |

**Example:** `-in:timeline` hides every timeline copy and leaves browser items.

!!! info "Info"
    `cl:A001_C002` lists that clip and the markers / notes that sit on it — useful when you want one camera roll's annotations in one view.

## Caption codes

| Code | Values |
|------|--------|
| `lg:` | Language code or name — `en`, `fr-FR`, `hi`, `english`, `french`, `hindi` (and native names). Match is from the start of a word, so `lg:en` is not French. |
| `cf:` | Format — `itt`, `srt`, `cea608` |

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

!!! info "Info"
    Without `st:hidden`, hidden markers stay out of the list, the kind counts, Number Sequence numbering, and Apply. See [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers).

## Practical recipes

| Goal | Try |
|------|-----|
| Only To Do markers in Scene 13 | `kd:marker mk:todo pj:Scene 13` |
| Clips whose new name still contains `TEMP` | `kd:clip nn:TEMP` |
| Everything already applied | `st:applied` |
| Browser compounds only | `kd:compound in:browser` |
| English ITT captions | `kd:caption lg:en cf:itt` |
| Hide completed markers | `-mk:completed` |
