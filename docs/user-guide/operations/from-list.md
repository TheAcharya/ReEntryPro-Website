---
title: "From List"
icon: octicons/file-code-24
---
# From List

![From List](/assets/rp-operations-10.png)
/// caption
From List
///

Rename rows from a list you type, paste, or **Import…** — one name per line, old → new pairs, or a CSV from [Export Current Names](/user-guide/main-window/#export-current-names).

Values are always **literal**. They are never [Metadata Tags](/user-guide/metadata-tags), and they are kept exactly (only spaces around an arrow are dropped).

## List

![List](/assets/rp-operations-10-1.png)
/// caption
List
///

How the names are read:

| Option | Meaning |
|--------|---------|
| **Automatic** | Chooses from the text <span class="md-badge">Default</span> |
| **In Order** | One new name per line, in File or Timeline Order |
| **Pairs (Old → New)** | Old name and new name on each line |
| **Exported Current Names** | CSV from File › Export Current Names… |

### Automatic

Chooses from the text: a header with ID and New Name is an exported list; two columns are pairs; one column is in order.

### In Order

One new name per line, given to the rows this card counts (after [Applies to](/user-guide/operations/#applies-to) and [Only when](/user-guide/operations/#only-when)), in File or Timeline Order. A row past the end of the list keeps its name with the note **No list entry**.

### Pairs (Old → New)

Each line is an old name and a new name, separated by a comma, semicolon, tab, or `→` / `->`. Every row whose name — as the cards above left it — matches an old name gets the new one. The first of a repeated old name wins.

### Exported Current Names

Use the CSV from File › Export Current Names…. Each line is matched to the exact row by its **ID** and its **current name** (and document). A row renamed since the export, or a list from another file, is left unchanged.

!!! info "Info"
    Edit only the **New Name** column in the spreadsheet. Changing Current Name or ID breaks the match.

## Parameters

| Field | What it does |
|-------|----------------|
| **Names** | The names — typed, pasted, or read in with **Import…** from a `.csv`, `.tsv`, or `.txt` file. **Clear** empties it |
| **Order** | [File Order](/user-guide/operations/number-sequence/#file-order-vs-timeline-order) <span class="md-badge">Default</span> or Timeline Order — In Order only |
| **Restart for each project** | Off <span class="md-badge">Default</span>. In Order only — count each project on its own, like Number Sequence |
| **Case sensitive** | Off <span class="md-badge">Default</span>. Pairs only — when on, old names must match letter case |

!!! info "Info"
    List values are always literal — never [Metadata Tags](/user-guide/metadata-tags). For tag-driven patterns use [Rename To](/user-guide/operations/rename-to) or [Number Sequence](/user-guide/operations/number-sequence) instead.

A status line under the names says what was read and how many rows it renames now. It turns orange when some lines cannot be used, repeat an earlier old name, or no longer match their row's current name.

## When to use it

- Paste a shot list of new names in order.
- Map `TEMP` → `FINAL` style pairs across many rows.
- Export Current Names, edit New Name in Numbers or Excel, then Import for a precise round trip.

!!! guide "[Using From List](/in-action/using-from-list.md/)"

<hr>

## Examples

### In order

Suppose three visible selected rows are named `Wide`, `Close`, and `Insert`. Set **List** to In Order and paste a list with one name per line: `A`, then `B`, then `C`. The New Names become `A`, `B`, and `C` in that order.

!!! info "Info"
    In Order assigns lines to rows this card **counts** — after [Applies to](/user-guide/operations/#applies-to) and [Only when](/user-guide/operations/#only-when) — in [File Order](/user-guide/operations/number-sequence/#file-order-vs-timeline-order) or Timeline Order.

### Short list

Suppose five markers are included in File Order, but the In Order list has only two lines: `A` and `B`. The first two rows become `A` and `B`. The remaining three keep their Current Names and show the note **No list entry**. Extra lines beyond the row count are ignored.

!!! info "Info"
    **No list entry** is not a problem row — it means the list ran out. Add lines or tighten selection; extra list lines past the row count are ignored.

### Restart per project

Suppose an In Order list is `A`, `B`, and `C`, and **Restart for each project** is on. Each project starts again at `A`. With Restart off, one continuous pass walks the list across projects. Switching **Order** between File and Timeline changes which row receives which line when play order differs from list order.

!!! info "Info"
    **Restart for each project** behaves like [Number Sequence](/user-guide/operations/number-sequence) — each project gets the first list line again when Restart is on.

### Pairs

Suppose the Current Name is `Scene12_Wide_TEMP`. Set **List** to Pairs and add the line `Scene12_Wide_TEMP → Scene12_Wide_FINAL` (a comma, tab, or `->` works the same way). That row’s New Name becomes `Scene12_Wide_FINAL`.

!!! info "Info"
    Automatic mode picks Pairs when the pasted text has two columns — commas, tabs, semicolons, and `→` / `->` all work as separators between old and new.

Every row whose current name equals the old side is renamed. One pair line that maps `Sound FX` to `SFX` updates all four `Sound FX` rows at once.

!!! info "Info"
    Pairs match the **whole** in-stack name, not a substring — for `TEMP` inside `Scene_TEMP`, use [Find & Replace](/user-guide/operations/find-replace) or a pair whose old side is the full Current Name.

### Pairs and letter case

Suppose the Current Name is `Sound FX`. Add a pair line `sound fx → SFX` and leave **Case sensitive** off. The names match ignoring case, so the New Name is `SFX`. Turn **Case sensitive** on, and that pair no longer matches `Sound FX`.

!!! info "Info"
    **Case sensitive** applies only to **Pairs** — it does not affect In Order or Exported Current Names modes.

### Literal list text

List values are never Metadata Tags. Suppose a pair renames `Penguin` to `[Scene] [Name]`. The New Name is exactly `[Scene] [Name]` — those brackets stay ordinary characters.

!!! info "Info"
    Brackets in the list are never tag chips — typed `[Scene]` does not pull the `Scene` Metadata Tag.

### Pairs after another card

Pairs always see the name left by the cards above. Put Find & Replace above From List: Find `Sound`, Replace `Noise`. Then add a pair `Noise FX → SFX`. Rows that are now `Noise FX` are renamed; the pair would not have matched the original `Sound FX` name.

!!! info "Info"
    Stack [Find & Replace](/user-guide/operations/find-replace) or [Trim](/user-guide/operations/trim) above From List when pairs should target normalised names, not opened Current Names.

### Exported Current Names

Choose File › Export Current Names…, open the CSV in a spreadsheet, and edit only the **New Name** column — for example turn three identical `Sound FX` rows into `Sound 1`, `Sound 2`, and `Sound 3`. Import that file on a From List card (Automatic or Exported Current Names). Each line matches by ID and current name. A row you renamed by hand since the export is left alone. A CSV from another document renames nothing.

!!! info "Info"
    Exported mode matches **ID** plus **Current Name** (the row's name now, including anything applied since the file was opened) plus document — edit only **New Name** in the sheet; changing ID or Current Name breaks the round trip.

### Applies to and Only when

Suppose the list is `First` then `Second`, **Applies to** is Marker Names, and **Only when** is `nm:sound`. Only matching marker rows consume list lines, in order among themselves. Other kinds keep their Current Names.

!!! info "Info"
    Filtered-out rows do not consume list positions — line 1 goes to the first row that matches **Applies to** and **Only when**, not the first visible row in the window.

### In Order with Only when: chapter markers

Suppose four markers are selected: two Chapter rows and two Standard rows. Set **List** to In Order, paste lines `CH-A`, `CH-B`, `STD-A`, and `STD-B`, set **Only when** to `mk:chapter`, and leave **Applies to** ticked for **Marker Names**. Only the two Chapter markers receive the first two lines (`CH-A`, `CH-B`) in File Order among themselves; Standard markers keep their Current Names and do not consume list entries.

!!! info "Info"
    Lines `STD-A` / `STD-B` in the list are unused here — only counted Chapter markers advance the line index.

### Pairs with Applies to: clips on one roll

Tick **Clips** under **Applies to**, set **Only when** to `cl:A001_C002`, set **List** to Pairs, and add a line `TEMP → FINAL`. Clips on that roll whose Current Name is exactly `TEMP` become `FINAL`; other clips and all marker rows are out of scope for this card.

!!! info "Info"
    Pairs on one roll often need `cl:` **Only when** — markers on the same roll keep their names when **Applies to** is **Clips** only.

### In Order with Only when: dialogue captions in timeline order

Suppose dialogue captions on the timeline are named `Line 1` and `Line 2`, and narration captions are also selected. Set **List** to In Order, set **Order** to Timeline Order, set **Only when** to `rl:dialogue in:timeline`, tick **Captions** under **Applies to**, and paste `DX-01` then `DX-02`. Matching dialogue captions take those names in timeline order; narration captions pass through unchanged.

!!! info "Info"
    **Timeline Order** plus `rl:dialogue` takes dialogue in play order. A caption counts as one row, however many lines it has.

### Pairs with Only when: temp-style names

Set **List** to Pairs, set **Only when** to `nm:temp|tmp`, leave **Case sensitive** off, and add `wide temp → Wide Final`. Any row whose Current Name matches the temp query and equals the old side of the pair (ignoring case) is renamed; rows without a temp-style name never see this card.

!!! info "Info"
    `nm:temp|tmp` filters rows before pair lookup — combine with **Case sensitive** off so the old side can match mixed-case Current Names.

### Applies to and Only when: exclude chapters from in-order pass

Set **List** to In Order, tick **Marker Names** under **Applies to**, set **Only when** to `-mk:chapter`, and paste `M-01`, `M-02`, and `M-03`. Non-Chapter markers consume lines in order; Chapter markers keep their Current Names and are not counted towards the list position.

!!! info "Info"
    `-mk:chapter` skips Chapter markers for both renaming and line consumption — unlike [Marker Type](/user-guide/operations/marker-type), which cannot use **Applies to**.

### In Order with Only when: event and camera

Set **List** to In Order, tick **Clips** under **Applies to**, set **Only when** to `ev:Day 03 cm:Alexa`, and paste `Alexa_A`, `Alexa_B`, and `Alexa_C`. Only Alexa clips in that event consume list lines in File Order; clips on other cameras or in other events keep their Current Names.

!!! info "Info"
    `ev:` and `cm:` together narrow one camera day — saved operations keep **Only when**; [Search](/user-guide/search) does not.

### In Order with Only when: empty Reel Metadata

Put `st:empty` in Search so empty Info fields appear, select the Reel rows you care about, set **List** to In Order, tick **Metadata** under **Applies to**, set **Only when** to `kd:reel st:empty`, and paste `A001`, `A002`, and `A003`. Empty Reel Metadata rows consume those lines in File Order; Scene and Take Metadata rows (even empty ones) do not match **Only when** and keep their Current Names.

!!! info "Info"
    `kd:reel` limits to Reel Info rows — empty Scene metadata needs `kd:scene st:empty`, not this **Only when** line alone.

### Empty list or card off

If the list is empty, every row keeps its Current Name. If the From List card is turned off, the whole card is skipped and its list is ignored until you turn it back on.

!!! info "Info"
    An empty list, or a card that is off, changes nothing and shows no notes.

!!! info "Info"
    A blank new name in the list leaves that row alone. A caption with several text blocks needs a new name with one line per block: in the list, put that name in double quotes so its line breaks stay inside it (`"Line one` ⏎ `Line two"`) — see [Captions](/user-guide/main-window/#captions).

!!! guide "[Export Current Names](/user-guide/main-window/#export-current-names) · [Operations](/user-guide/operations) · [Number Sequence](/user-guide/operations/number-sequence)"
