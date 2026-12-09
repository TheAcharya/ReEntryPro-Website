---
title: "Rename To"
icon: octicons/pencil-24
---
# Rename To

![Rename To](/assets/rp-operations-06.png)
/// caption
Rename To
///

Build the **whole** new name from text and [Metadata Tags](/user-guide/metadata-tags). The card starts as `Name` <span class="md-badge">Default</span> — the name as the cards above left it — so you can extend it or replace it entirely.

## Parameters

| Field | What it does |
|-------|----------------|
| **New name** | The complete new name: text and Metadata Tags |

!!! info "Info"
    `Name` in **Rename To** is the in-progress name from cards above. Every other tag reads this row’s own metadata — never another row’s preview. See [Metadata Tags](/user-guide/metadata-tags).

## When to use it

Use Rename To when Prefix and Suffix would fight each other, or when the new name should follow a pattern such as `Project`_`Clip Name`_`Name`.

!!! guide "[Using Rename To](/in-action/using-rename-to.md/)"

<hr>

## Examples

### Keep the name, add structure

Suppose the Current Name is `Wide`, the Project is `Sc12`, and the Clip Name is `A002_C001`. Build **New name** as `Project`, then `_`, then `Clip Name`, then `_`, then `Name`. The New Name becomes `Sc12_A002_C001_Wide`.

!!! info "Info"
    The default **New name**, `Name` alone, keeps the stack output — add tags and punctuation when you want a fixed pattern for every matching row.

### Clip and marker type

Suppose the Current Name is `TODO fix audio` on clip `Broll_Park`, and the marker type is To Do. Build **New name** as `Clip Name`, then ` · `, then `Marker Type`. The New Name becomes `Broll_Park · To Do`.

!!! info "Info"
    `Marker Type` in the pattern is label text only — pair with [Marker Type](/user-guide/operations/marker-type) when you need to change the real marker type in Final Cut Pro.

### Original name in the pattern

Suppose earlier cards in the stack changed the name to `WIDE`, while the Original Name at open was `wide_shot`. Build **New name** as `Original Name`, then ` (`, then `Name`, then `)`. The New Name becomes `wide_shot (WIDE)`.

!!! info "Info"
    `Original Name` is frozen at open; `Name` tracks cards above Rename To — useful for audit trails after [Change Case](/user-guide/operations/change-case).

### Caption language in the name

Suppose the Current Name is `Hello there` on an ITT caption whose language is English. Build **New name** as `Caption Format`, then `-`, then `Caption Language`, then `: `, then `Name`. The New Name becomes `ITT-English: Hello there`.

!!! info "Info"
    Caption tags (`Caption Format`, `Caption Language`) apply to caption rows, and so does `Role` — combine with [Applies to](/user-guide/operations/#applies-to) **Captions** when clips in the same selection should keep their names.

### Scene-style marker labels

Suppose the Current Name is `Pickup` in project `Scene_12`. Build **New name** as `Project`, then `-`, then `Marker Name`. The New Name becomes `Scene_12-Pickup`.

!!! info "Info"
    `Marker Name` is the marker’s own title field; on marker rows it often matches Current Name unless an earlier card changed `Name`.

### Event then current name

Suppose the Current Name is `Wide` and the Event is `Day_01`. Build **New name** as `Event`, then `/`, then `Name`. The New Name becomes `Day_01/Wide`.

### After Find & Replace in the stack

The `Name` tag is whatever the cards above this one produced. Suppose the Current Name at open is `TEMP` and the Clip Name is `A001_C003`. Put Find & Replace above Rename To: Find `TEMP`, Replace `FINAL`. Then set **New name** to `Clip Name`_`Name`. The New Name becomes `A001_C003_FINAL`.

!!! info "Info"
    Put [Find & Replace](/user-guide/operations/find-replace) **above** Rename To when cleanup should run before the final pattern — `Name` in **Rename To** then picks up `FINAL`, not `TEMP`.

### Missing tag

Suppose the Current Name is `Pickup` and the row has no Project. If **Rename To** needs `Project`_`Clip Name`_`Name`, the card cannot build a complete name. The New Name stays `Pickup`, and a grey note such as **No Project** appears under it.

!!! info "Info"
    One missing tag leaves the whole name unchanged — the same rule as every card that takes tags, such as [Prefix](/user-guide/operations/prefix) and [Suffix](/user-guide/operations/suffix). See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

### Applies to: clips on one reel

Suppose clips `Wide` and `CU` are on reel `A001`, and clip `OTS` is on reel `B001`. Tick **Clips** under **Applies to**, set **Only when** to `re:A001`, and build **New name** as `Reel`, then `_`, then `Name`. The matching clips become `A001_Wide` and `A001_CU`; `OTS` keeps its Current Name.

!!! info "Info"
    On a clip row, `Clip Name` is the clip's own name, so `Clip Name` then `Name` would repeat it (`Wide_Wide`). Use `Reel` (or another Info tag) for the roll, and keep `Name` so clips on the same reel still get different New Names.

### Only when: chapter markers

Suppose markers include Chapter `Part 1` and Standard `Sting`. Set **Only when** to `mk:chapter`, leave **Applies to** on All Items, and build **New name** as `CH: `, then `Name`. Chapter marker New Names become `CH: Part 1`; Standard markers and non-marker rows pass through unchanged.

!!! info "Info"
    `mk:chapter` on [Only when](/user-guide/operations/#only-when) limits the rebuild — same code works in [Search](/user-guide/search) to pre-filter the list before you stack cards.

### Applies to captions with Only when: applied rows

Tick **Captions** under **Applies to**, set **Only when** to `st:applied`, and build **New name** as `Caption Language`, then `: `, then `Name`. Only caption rows already renamed since the file was opened are rebuilt; captions that still match the opened names, and all non-caption kinds, are left alone.

!!! info "Info"
    `st:applied` means the row’s name already diverged from its opened name in this session — handy for a second-pass caption format after an earlier stack.

### Only when: markers excluding chapters

Set **Only when** to `kd:marker -mk:chapter` and build **New name** as `Marker Type`, then ` · `, then `Name`. To Do and Completed markers become names such as `To Do · Fix audio`; Chapter markers do not match **Only when** and keep their Current Names.

!!! info "Info"
    Rebuilding from `Marker Type` plus `Name` replaces the entire string — for a small suffix, [Suffix](/user-guide/operations/suffix) with `-mk:chapter` may be simpler.

### Applies to Metadata with Only when: empty Scene

With Metadata visible (and Search `st:empty` if needed so empty Info fields appear), tick **Metadata** under **Applies to**, set **Only when** to `kd:scene st:empty`, and build **New name** as `TBD`. Empty Scene Metadata rows become `TBD`; Reel, Take, and non-empty Scene rows pass through.

!!! info "Info"
    Metadata renames change the Info field’s displayed value — use `st:empty` in Search when empty Scene rows are hidden. Saved operations keep **Only when** `kd:scene st:empty`.

### Only when: reel and camera angle on clips

Tick **Clips** under **Applies to**, set **Only when** to `re:A001 an:A`, and build **New name** as `Reel`, then `_`, then `Camera Angle`, then `_`, then `Name`. Matching clips rebuild from those tags; clips on other reels or angles keep their Current Names.

!!! info "Info"
    `re:` and `an:` narrow clip rows before tags resolve — duplicate `Wide` names on different reels or angles can share one **Rename To** pattern safely.

!!! guide "[Metadata Tags](/user-guide/metadata-tags) · [Operations](/user-guide/operations)"
