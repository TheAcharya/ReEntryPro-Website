---
title: "Number Sequence"
icon: octicons/number-24
---
# Number Sequence

![Number Sequence](/assets/rp-operations-08.png)
/// caption
Number Sequence
///

Add a running number before or after the name, such as `Wide 01`, `OTS 02`, `CU 03`. Choose where the count starts, how much it goes up by, how many digits it has, and the order the rows are counted in.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Use original names](#use-original-names) | Numbers each row's own name; off numbers the Base name instead. On <span class="md-badge">Default</span> for a new card, off when you switch a card to Number Sequence |
| [Base name](#base-name) | Shown when Use original names is off: the name to number, from text, tags, or both |
| [Starting number](#starting-number) | The first number, from `0` to `999,999`. `1` <span class="md-badge">Default</span> |
| [Step](#step) | How much each number goes up by, from `1` to `1,000`. `1` <span class="md-badge">Default</span> |
| [Number of digits](#number-of-digits) | The least number of digits, padded with zeros, from `1` to `12`. `2` <span class="md-badge">Default</span> |
| [Separator](#separator) | What goes between the name and the number: `Space` <span class="md-badge">Default</span>, `Hyphen (-)`, `Underscore (_)`, `Period (.)`, or `None` |
| [Location](#location) | Where the number goes: `Before name` or `After name` <span class="md-badge">Default</span> |
| [Order](#order) | The order rows are counted in: `File Order` <span class="md-badge">Default</span> or `Timeline Order` |
| [Restart for each project](#restart-for-each-project) | Starts counting again in each project. Off <span class="md-badge">Default</span> |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Use original names

On <span class="md-badge">Default</span>: each row keeps its own name and gains a number (`Wide 01`, `OTS 02`). Off: every row gets the Base name with a number (`Shot 01`, `Shot 02`).

### Base name

Shown when `Use original names` is off. The name to number. Type text, insert [Metadata Tags](/user-guide/metadata-tags) with the + button, or both. Left empty, the row's own name is used.

!!! info "Info"
    If a tag has no value for a row (for example No Event), that row keeps its name and a grey note says why. It still takes its place in the count, so the next number skips one. To keep the numbers continuous, set Only when to the matching code with `*`, such as `ev:*`.

### Starting number

The first number, from `0` to `999,999`. `1` <span class="md-badge">Default</span>.

### Step

How much each number goes up by, from `1` to `1,000`. `1` <span class="md-badge">Default</span>. A step of `10` gives `010`, `020`, `030`, leaving room to add shots later.

### Number of digits

The least number of digits, from `1` to `12`; shorter numbers are padded with zeros. `2` <span class="md-badge">Default</span>, so `1` is written `01`. A longer number is never cut.

### Separator

What goes between the number and the name.

![Separator](/assets/rp-operations-08-1.png)
/// caption
Separator
///

| Option | `Wide`, number after the name |
|--------|-------------------------------|
| Space | `Wide 01` <span class="md-badge">Default</span> |
| Hyphen (-) | `Wide-01` |
| Underscore (_) | `Wide_01` |
| Period (.) | `Wide.01` |
| None | `Wide01` |

### Location

Where the number goes: Before name or After name <span class="md-badge">Default</span>.

### Order

The order the rows are counted in.

![Order](/assets/rp-operations-08-2.png)
/// caption
Order
///

| Option | Counts rows |
|--------|-------------|
| File Order | As they are listed <span class="md-badge">Default</span> |
| Timeline Order | As they play on their project's timeline, so markers on connected clips fall in place. Rows that never play on a timeline (project rows, browser clips) follow, in list order |

### Restart for each project

Off <span class="md-badge">Default</span>. When on, the count starts again from Starting number in each project. Rows outside a project, and project rows themselves, are counted once per document.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! info "Info"
    Only the rows this card changes are counted: selected, visible, inside Applies to, and matching Only when. A row left out takes no number, and neither does a row that cannot be renamed, such as a locked caption. Each Number Sequence card keeps its own count.

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Number each name

Separator `Underscore (_)` · the rest as default

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide_01` |
| `OTS` | `OTS_02` |
| `CU` | `CU_03` |

#### One base name for every row

`Use original names` off · Base name `Shot` · Location `Before name`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `01 Shot` |
| `OTS` | `02 Shot` |

The rows' own names are replaced by the base name.

#### Every separator

Separator varies · the rest as default

| Separator | Current Name | New Name |
|-----------|--------------|----------|
| Space | `Wide` | `Wide 01` |
| Hyphen (-) | `Wide` | `Wide-01` |
| Underscore (_) | `Wide` | `Wide_01` |
| Period (.) | `Wide` | `Wide.01` |
| None | `Wide` | `Wide01` |

### Counting

#### Start at four

Starting number `4`

| Current Name | New Name |
|--------------|----------|
| `Take` | `Take 04` |
| `Take` | `Take 05` |
| `Take` | `Take 06` |

Rows with the same name still get different numbers.

#### Step of ten, before the name

Starting number `10` · Step `10` · Number of digits `3` · Separator `Hyphen (-)` · Location `Before name`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `010-Wide` |
| `OTS` | `020-OTS` |

#### Restart in each project

`Restart for each project` on

| Project | Current Name | New Name |
|---------|--------------|----------|
| Scene_01 | `Wide` | `Wide 01` |
| Scene_01 | `CU` | `CU 02` |
| Scene_02 | `Wide` | `Wide 01` |
| Scene_02 | `OTS` | `OTS 02` |

With it off, Scene_02 would carry on with `03` and `04`.

### Tags

Tags come from the + button; each one is explained in [Metadata Tags](/user-guide/metadata-tags).

#### Project as the base name

`Use original names` off · Base name the `Project` tag

| Current Name | Project | New Name |
|--------------|---------|----------|
| `Wide` | `Scene_12` | `Scene_12 01` |
| `OTS` | `Scene_12` | `Scene_12 02` |

### Edge cases

#### Missing tag in the base name

`Use original names` off · Base name the `Event` tag

| Current Name | Event | New Name |
|--------------|-------|----------|
| `Wide` | `Day_01` | `Day_01 01` |
| `OTS` | *(none)* | `OTS` · No Event |
| `CU` | `Day_01` | `Day_01 03` |

The row without an event keeps its name but still takes number `02`. Set Only when to `ev:*` to count only rows with an event.

### In the stack

#### After a Prefix

Card 1, [Prefix](/user-guide/operations/prefix): Prefix `Shot␣` · Card 2: Separator `Underscore (_)`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `A` | `Shot A` | `Shot A_01` |

The number is added to the name the cards above left.

#### Prefix and number To Do markers only

Card 1, [Prefix](/user-guide/operations/prefix): Prefix `SHOT-` · Only when `mk:todo` · Card 2: Separator `Hyphen (-)` · Only when `mk:todo`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Wide` | `SHOT-Wide-01` |
| To Do marker | `CU` | `SHOT-CU-02` |
| Chapter marker | `Intro` | `Intro` |

Give both cards the same Only when so neither touches the chapter.

### With Applies to and Only when

#### Number To Do markers only

Only when `mk:todo` · Separator `Underscore (_)`

| Row | Current Name | New Name |
|-----|--------------|----------|
| To Do marker | `Task A` | `Task A_01` |
| Chapter marker | `Intro` | `Intro` |
| To Do marker | `Task B` | `Task B_02` |
| Standard marker | `Sting` | `Sting` |
| To Do marker | `Task C` | `Task C_03` |

Rows that do not match take no number, so the To Do markers count `01`, `02`, `03`.

#### Timeline order in one project

Applies to `Marker Names` · Only when `in:timeline pj:Scene 13` · Order `Timeline Order` · Location `Before name`

| Row | Plays at | Current Name | New Name |
|-----|----------|--------------|----------|
| Marker in Scene 13 | `00:00:05:00` | `Task` | `01 Task` |
| Marker in Scene 13 | `00:00:12:00` | `Task` | `02 Task` |
| Marker in Scene 09 | `00:00:02:00` | `Task` | `Task` |

#### Clips that have a scene

Applies to `Clips` · Only when `sc:*` · `Use original names` off · Base name `Take` · Number of digits `3` · Location `Before name`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | `13A` | `A001_C002` | `001 Take` |
| Clip | *(none)* | `A001_C003` | `A001_C003` |
| Clip | `13B` | `A001_C004` | `002 Take` |

#### Browser compound clips in one event

Applies to `Compound Clips` · Only when `ev:Day 03 in:browser` · Separator `Underscore (_)`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Compound clip in Day 03 | `Comp` | `Comp_01` |
| Compound clip in Day 03 | `Comp` | `Comp_02` |
| Compound clip on a timeline | `Comp` | `Comp` |

Duplicate names in the browser are easy to mix up; numbering them makes each one unique.

#### Captions renamed earlier

Applies to `Captions` · Only when `st:applied` · Location `Before name`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Caption applied earlier | `Hello there` | `01 Hello there` |
| Caption not yet renamed | `Good night` | `Good night` |
| Caption applied earlier | `See you` | `02 See you` |

`st:applied` finds rows renamed by an earlier Apply since the file was opened.

!!! guide "[Using Number Sequence](/in-action/using-number-sequence/)"
