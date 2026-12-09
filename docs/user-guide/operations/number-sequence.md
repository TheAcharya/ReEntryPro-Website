---
title: "Number Sequence"
icon: octicons/number-24
---
# Number Sequence

![](/assets/rp-operations-08.png)
/// caption
Number Sequence
///

Add a running number before or after the name — padding, step, separator, order, and optional restart per project.

## Parameters

| Field | What it does |
|-------|----------------|
| **Use original names** | Off <span class="md-badge">Default</span>: number a **Base name** you type. On: number each row's current name |
| **Base name** | Text and [Metadata Tags](/user-guide/metadata-tags) used when Use original names is off |
| **Starting number** | The first number (0–999,999) — `1` <span class="md-badge">Default</span> |
| **Step** | How much each number increases (1–1000) — `1` <span class="md-badge">Default</span>. Step `10` with 3 digits gives `010`, `020`, `030` |
| **Number of digits** | Minimum digit width, padded with zeros (1–12) — `2` <span class="md-badge">Default</span> |
| **Location** | Before name, or After name <span class="md-badge">Default</span> |
| **Order** | [File Order](#file-order-vs-timeline-order) <span class="md-badge">Default</span> or Timeline Order |
| **Restart for each project** | Off <span class="md-badge">Default</span>. When on, numbering starts again inside each project |

## Separator

![](/assets/rp-operations-08-1.png)
/// caption
Separator
///

What sits between the number and the name:

| Option | Example on `Wide` after name |
|--------|------------------------------|
| **Space** | `Wide 01` <span class="md-badge">Default</span> |
| **Hyphen** | `Wide-01` |
| **Underscore** | `Wide_01` |
| **Period** | `Wide.01` |
| **None** | `Wide01` |

## File Order vs Timeline Order

![](/assets/rp-operations-08-2.png)
/// caption
Order
///

| Order | Behaviour |
|-------|-----------|
| **File Order** | The order rows appear in the list <span class="md-badge">Default</span> |
| **Timeline Order** | The order rows play on their project's timeline. Rows with no play time (project rows, many browser items, and similar) follow afterwards in list order |

!!! info "Info"
    Only selected, visible rows inside this card's [Applies to](/user-guide/operations/#applies-to) receive numbers. Rows that cannot be renamed (for example a locked caption) are skipped and do not consume a number.

## Restart for each project

When **Restart for each project** is on, each project in each document gets its own sequence from **Starting number**. Rows outside a project (project rows themselves, browser clips) count once per document.

!!! guide "[Using Number Sequence](/in-action/using-number-sequence.md/)"

<hr>

## Examples

### Simple suffix numbers

Suppose three included rows are named `Wide`, `OTS`, and `CU`. Turn **Use original names** on, set **Starting number** to `1`, **Step** to `1`, **Number of digits** to `2`, **Separator** to Underscore, and **Location** to After name. The New Names become `Wide_01`, `OTS_02`, and `CU_03`.

!!! info "Info"
    Numbers attach only to rows this card counts — selected, visible, and inside [Applies to](/user-guide/operations/#applies-to). Skipped or filtered rows do not consume a number.

### Prefix with step 10

Suppose the included rows include `Wide` and `OTS`. Set **Location** to Before name, **Starting number** to `10`, **Step** to `10`, **Number of digits** to `3`, and **Separator** to Hyphen. The New Names become `010-Wide` and `020-OTS`.

!!! info "Info"
    **Step** adds to the counter per counted row (`10`, `20`, `30` here). **Number of digits** is a minimum width only — it does not change the step value.

### Start mid-sequence

Suppose you want numbering to begin at four. Turn **Use original names** on, set **Starting number** to `4`, **Number of digits** to `2`, **Location** to After name, and **Separator** to Space. The first included `Take` becomes `Take 04`, and the third included `Take` becomes `Take 06`.

!!! info "Info"
    With **Use original names** on, identical Current Names still get different numbers — the stem is per row; only the counter is shared across the sequence.

### Base name instead of original

Turn **Use original names** off and set **Base name** to `Shot`, **Location** to Before name, **Separator** to Space, and **Number of digits** to `2`. The Current Names (for example `Wide` and `OTS`) are ignored for the stem. The New Names become `01 Shot` and `02 Shot`.

!!! info "Info"
    **Base name** replaces the visible name stem — use it for uniform labels (`01 Shot`) when per-row Current Names should not appear in the result.

### Base name with a tag

Turn **Use original names** off, insert the `Project` Metadata Tag into **Base name**, set **Location** to After name, and **Separator** to Space. For rows in project `Scene_12`, the New Names become `Scene_12 01`, `Scene_12 02`, and so on.

!!! info "Info"
    Tags in **Base name** follow the same missing-value rules as [Rename To](/user-guide/operations/rename-to): a row without `Project` keeps its name and shows a grey note. It still takes its place in the count, so the numbers show a gap there; set **Only when** to `pj:*` to count only rows that have a project.

### Separators

Turn **Use original names** on, **Starting number** at `1`, **Number of digits** at `2`, and **Location** on After name. Changing only **Separator** on a Current Name of `Wide` gives `Wide 01` (Space), `Wide-01` (Hyphen), `Wide_01` (Underscore), `Wide.01` (Period), or `Wide01` (None).

!!! info "Info"
    **Separator** None glues digits directly (`Wide01`) — pick Hyphen or Underscore when sorting or spotting in a spreadsheet later.

### Restart per project

Suppose two projects each have selected markers, with **Starting number** `1`, **Number of digits** `2`, **Location** After name, **Separator** Space, and **Restart for each project** on. In Scene_01, `Wide` and `CU` become `Wide 01` and `CU 02`. In Scene_02, numbering starts again, so `Wide` and `OTS` become `Wide 01` and `OTS 02`. With Restart off, Scene_02 would continue as `03`, `04`.

!!! info "Info"
    **Restart for each project** restarts at **Starting number** in each project in each document. Browser clips and project rows outside a project still count once per document — see the section above on restart behaviour.

### After a Prefix in the stack

Suppose the Current Name is `A`. Put a Prefix card with `Shot ` above Number Sequence so the name becomes `Shot A` first. Then set Number Sequence to **Number of digits** `2`, **Separator** Underscore, and **Location** After name. On the third included row, the New Name is `Shot A_03`.

!!! info "Info"
    Number Sequence numbers the name **after** cards above it — put [Prefix](/user-guide/operations/prefix) higher when the number should sit after a shared stem (`SHOT-Wide-01`).

### Missing tag in the base name

Turn **Use original names** off and put the `Event` Metadata Tag in **Base name**. If a row has no Event, the card cannot build a stem. That row keeps its Current Name, with a grey note such as **No Event**.

!!! info "Info"
    A row skipped for a missing tag still takes its place in the count, so the next row's number shows a gap. To keep the numbers continuous, set **Only when** to `ev:*` so only rows with an event are counted.

### Only when: count to-do markers only

Suppose five markers are selected but only three are To Do rows named `Task A`, `Task B`, and `Task C`; Chapter and Standard markers sit in the same selection. Turn **Use original names** on, set **Only when** to `mk:todo`, set **Starting number** to `1`, **Number of digits** to `2`, **Separator** to Underscore, and **Location** to After name. Only the three To Do markers are numbered (`Task A_01`, `Task B_02`, `Task C_03`). Chapter and Standard markers keep their names and do not consume sequence numbers.

!!! info "Info"
    **Only when** `mk:todo` is the counter filter — Chapter markers in the selection are invisible to this card and do not steal `01`, `02`, `03`.

### Applies to markers with Only when: timeline order in one project

Tick **Marker Names** under **Applies to**, set **Only when** to `in:timeline pj:Scene 13`, set **Order** to Timeline Order, **Starting number** to `1`, **Number of digits** to `2`, **Separator** to Space, and **Location** to Before name. Only timeline markers in that project receive numbers in play order (`01 Task`, `02 Task`, …). Browser-only markers and rows outside the project are skipped for counting.

!!! info "Info"
    **Timeline Order** follows play time on that project’s timeline; rows with no play time fall back to list order — same rules as [From List](/user-guide/operations/from-list) **In Order**.

### Stack: prefix then number with Only when

Suppose two To Do markers are named `Wide` and `CU` and a Chapter marker is `Intro` in the same selection. On a Prefix card above Number Sequence, type `SHOT-` into **Prefix** and set **Only when** to `mk:todo`. On Number Sequence, set **Only when** to `mk:todo` as well, turn **Use original names** on, **Number of digits** to `2`, **Separator** to Hyphen, and **Location** to After name. To Do New Names become `SHOT-Wide-01` and `SHOT-CU-02`; the Chapter marker stays `Intro` with no prefix and no number.

!!! info "Info"
    Repeat `mk:todo` on both cards so Prefix and numbers never touch Chapter rows — [Marker Type](/user-guide/operations/marker-type) has no **Applies to** to narrow type changes.

### Only when: clips with a scene value

Set **Only when** to `kd:clip sc:*`, tick **Clips** under **Applies to**, turn **Use original names** off, set **Base name** to `Take`, **Location** to Before name, **Separator** to Space, and **Number of digits** to `3`. Only clips that have any Scene value are numbered (`001 Take`, `002 Take`, … among matching clips). Clips with an empty Scene do not join the sequence.

!!! info "Info"
    `kd:clip` with **Applies to** **Clips** is redundant but documents intent; `sc:*` excludes empty Scene clips from the counter.

### Applies to compounds with Only when: event

Tick **Compound Clips** under **Applies to**, set **Only when** to `ev:Day 03 in:browser`, turn **Use original names** on, set **Starting number** to `1`, **Number of digits** to `2`, **Separator** to Underscore, and **Location** to After name. Browser compound clips in that event are numbered (`Comp_01`, `Comp_02`, … among themselves). Timeline compounds and clips in other events do not consume numbers.

!!! info "Info"
    The sequence runs only among rows that match **Applies to** and **Only when** — compounds elsewhere keep their names and do not shift numbering here.

### Only when: captions already applied since open

Tick **Captions** under **Applies to**, set **Only when** to `st:applied kd:caption`, turn **Use original names** on, set **Number of digits** to `2`, **Separator** to Space, and **Location** to Before name. Only caption rows that were renamed earlier in this session (since the file was opened) join the sequence; captions that still match the opened names are skipped for counting.

!!! info "Info"
    `st:applied` is useful after a first caption pass — number only lines you already changed. Locked captions are skipped and do not consume numbers.

!!! guide "[Operations](/user-guide/operations) · [Metadata Tags](/user-guide/metadata-tags)"
