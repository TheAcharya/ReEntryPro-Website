---
title: "Suffix"
icon: octicons/move-to-end-24
---
# Suffix

![Suffix](/assets/rp-operations-04.png)
/// caption
Suffix
///

Add text at the **end** of the name. The field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Suffix** | Text and optional tags appended after the current name |

!!! info "Info"
    Suffix appends to the in-progress name from cards above — same stack rule as [Prefix](/user-guide/operations/prefix). For a full pattern rebuild, [Rename To](/user-guide/operations/rename-to) is often clearer than stacking Prefix and Suffix.

!!! guide "[Using Suffix](/in-action/using-suffix.md/)"

<hr>

## Examples

### Fixed suffix

Suppose the Current Name is `Wide`. Type `_v2` into the **Suffix** field. The New Name becomes `Wide_v2`.

### Marker type as suffix

Suppose the Current Name is `Pickup audio` on a To Do marker. Type ` (` into **Suffix**, insert the `Marker Type` Metadata Tag, then type `)`. The New Name becomes `Pickup audio (To Do)`.

!!! info "Info"
    `Marker Type` in the suffix is display text — use [Marker Type](/user-guide/operations/marker-type) below Suffix when you need to change the actual type in Final Cut Pro.

### Timecode stamp

Suppose the Current Name is `Reaction` and that row’s Timecode is `01:02:15:08`. Type ` @` into **Suffix**, then insert the `Timecode` Metadata Tag. The New Name becomes `Reaction @01:02:15:08`.

!!! info "Info"
    `Timecode` comes from the row’s play position — browser-only rows may show **No Timecode** and skip the suffix; see [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

### Special characters

Suppose the Current Name is `A.1`. Type `/B:C` into **Suffix**. Those characters are kept as typed, so the New Name is `A.1/B:C`.

!!! info "Info"
    Slashes and colons in **Suffix** are literal — they are not path or tag syntax unless you insert a real Metadata Tag chip.

### Empty suffix

Suppose the Current Name is `Interview` and the **Suffix** field is empty. The card adds nothing, so the New Name stays `Interview`.

### Typed brackets stay literal

Anything you type is ordinary text — it is never turned into a Metadata Tag. Suppose the Current Name is `Take`. If you type ` [Project]` into **Suffix**, the New Name is `Take [Project]` with those brackets left as literal characters.

### Two Suffix cards in the stack

Cards run from top to bottom. Suppose the Current Name is `Take`. Add one Suffix card with ` 1`, then another below it with ` 2`. After both run, the New Name is `Take 1 2`.

!!! info "Info"
    The **lower** Suffix card appends outermost — order is `Take` → add ` 1` → add ` 2`. Pair with [Number Sequence](/user-guide/operations/number-sequence) when you need unique numbers instead of fixed text.

### Suffix with Marker Type

You can rename and change type in one Apply. Put a Suffix card with ` ✓` above a [Marker Type](/user-guide/operations/marker-type) card set From **To Do** → **Completed**. For a Current Name of `Fix colour`, the New Name becomes `Fix colour ✓` and the New Name column also shows a green **To Do → Completed** type line.

!!! info "Info"
    The order of the two cards does not matter: Suffix changes the name and Marker Type changes the type. Set **Only when** to `mk:todo` on the Suffix card so Chapter and Standard markers in the selection do not gain the tick.

### Missing tag

Suppose the Current Name is `Reaction` and the row has no Timecode. If **Suffix** is ` @` plus the `Timecode` tag, the card cannot build a complete suffix. The New Name stays `Reaction`, and a grey note such as **No Timecode** appears under it.

!!! info "Info"
    Partial tags fail the whole suffix — the row stays at its Current Name until every required tag resolves. See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

### Applies to: captions with Only when: dialogue role

Suppose dialogue captions are named `Line 1` and narration captions are `Line 2`. Tick **Captions** under **Applies to**, set **Only when** to `rl:dialogue`, and type `_DX` into **Suffix**. Dialogue caption New Names become `Line 1_DX`; narration captions and all non-caption rows pass through unchanged.

!!! info "Info"
    [Applies to](/user-guide/operations/#applies-to) **Captions** with `rl:dialogue` limits suffixes to dialogue lines. On a caption with several lines, the suffix goes at the end of the last line.

### Only when: to-do markers in a project

Suppose project `Scene 13` has To Do marker `Fix colour` and Completed marker `Fix gate`. Set **Only when** to `mk:todo pj:Scene 13`, type ` (pending)` into **Suffix**, and leave **Applies to** on All Items. Only matching To Do markers gain the suffix; Completed markers and markers in other projects are unchanged.

!!! info "Info"
    `pj:` scopes by project; `mk:todo` scopes by marker type — combine when the same suffix must not leak to Completed rows or other scenes.

### Applies to marker names with Only when: not chapter

Tick **Marker Names** under **Applies to**, set **Only when** to `-mk:chapter`, and type ` ✓` into **Suffix**. Standard, To Do, and Completed markers append the tick; Chapter markers are excluded by **Only when** even though they are marker name rows.

!!! info "Info"
    `-mk:chapter` excludes Chapter markers from the suffix — same exclusion pattern as completing to-dos without touching chapters on [Marker Type](/user-guide/operations/marker-type).

### Only when: temp-style names on any kind

Suppose clips and markers both include `Broll_TEMP`. Set **Only when** to `nm:temp|tmp`, type `_FINAL` into **Suffix**, and leave **Applies to** on All Items. Every row whose Current Name matches the temp query becomes `Broll_TEMP_FINAL`; `Broll_FINAL` without a matching name pattern is left alone.

!!! info "Info"
    `nm:temp|tmp` matches name text, not the word “final” in metadata — rows already named `Broll_FINAL` skip this card. For pair-style `TEMP` → `FINAL`, [From List](/user-guide/operations/from-list) **Pairs** or [Find & Replace](/user-guide/operations/find-replace) may be faster.

### Only when: take and scene together

Suppose markers and clips in Scene `13A` include Take `3` rows named `Reaction` and Take `4` rows also named `Reaction`. Set **Only when** to `sc:13A tk:3`, type `_T3` into **Suffix**, and leave **Applies to** on All Items. Matching Take `3` rows become `Reaction_T3`; Take `4` and rows outside Scene `13A` pass through.

!!! info "Info"
    Duplicate Current Names on different takes need **Only when** (`sc:`, `tk:`) — Suffix alone would tag every `Reaction` in the selection.

### Applies to Marker Notes with Only when: one clip

Suppose Marker Notes on clip `A001_C002` read `Need ADR` and notes on another clip read the same text. Tick **Marker Notes** under **Applies to**, set **Only when** to `cl:A001_C002`, and type ` · check` into **Suffix**. Only notes on that clip gain the suffix; identical notes elsewhere stay unchanged.

!!! info "Info"
    **Marker Notes** under [Applies to](/user-guide/operations/#applies-to) edits note fields, not marker **names** — use **Marker Names** when the suffix belongs on the marker title.

!!! guide "[Prefix](/user-guide/operations/prefix) · [Metadata Tags](/user-guide/metadata-tags)"
