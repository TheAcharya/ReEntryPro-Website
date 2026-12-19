---
title: "From List"
icon: octicons/file-code-24
---
# From List

![From List](/assets/rp-operations-10.png)
/// caption
From List
///

Rename rows from a list of names you type, paste, or import: one new name per line, old and new names in pairs, or a spreadsheet made with [Export Current Names](/user-guide/main-window/#export-current-names).

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [List](#list) | How the names are read: `Automatic` <span class="md-badge">Default</span>, `In Order`, `Pairs (Old → New)`, or `Exported Current Names` |
| [Names](#names) | The list itself: typed, pasted, or imported from a file |
| [Order](#order) | In Order only: `File Order` <span class="md-badge">Default</span> or `Timeline Order` |
| [Restart for each project](#restart-for-each-project) | In Order only: starts again from the first line in each project. Off <span class="md-badge">Default</span> |
| [Case sensitive](#case-sensitive) | Pairs only: whether old names must match letter case. Off <span class="md-badge">Default</span> |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### List

How the names are read.

![List](/assets/rp-operations-10-1.png)
/// caption
List
///

| Option | Reads |
|--------|-------|
| [Automatic](#automatic) | Whichever of the three below the text looks like <span class="md-badge">Default</span> |
| [In Order](#in-order) | One new name per line, given to the rows in order |
| [Pairs (Old → New)](#pairs-old-new) | An old name and a new name on each line |
| [Exported Current Names](#exported-current-names) | A spreadsheet from `File` → `Export Current Names…` |

#### Automatic

Reads a list with an ID and a New Name column as Exported Current Names, two columns as Pairs, and one column as In Order. The status line says which it chose.

#### In Order

One new name per line. The first line goes to the first row this card counts, the second line to the second row, and so on, in File or Timeline Order. A row past the end of the list keeps its name, with the note No list entry; extra lines are ignored.

#### Pairs (Old → New)

Each line is an old name and a new name, separated by a comma, a semicolon, a tab, `→`, or `->`. Every row whose whole name, as the cards above left it, equals an old name gets the new name. If an old name appears twice, the first line wins.

#### Exported Current Names

The CSV from `File` → `Export Current Names…`, edited in a spreadsheet. Each line is matched to its exact row by its ID, its Current Name, and its document. A row renamed since the export, or a list made from another file, is left unchanged.

!!! warning "Warning"
    In the spreadsheet, edit only the New Name column. Changing the ID or Current Name stops a line from matching its row.

### Names

The list itself. Type or paste it, or choose `Import…` to read a `.csv`, `.tsv`, or `.txt` file. Clear empties it.

Under the list, a status line says how it was read and how many rows it renames now. It turns orange when some lines cannot be used, repeat an earlier old name, or no longer match their row's current name.

!!! info "Info"
    Names are used exactly as written. They are never [Metadata Tags](/user-guide/metadata-tags): `[Scene]` in a list is the text `[Scene]`. Spaces around an arrow are dropped. A blank new name leaves its row alone.

!!! info "Info"
    A caption with several text blocks needs a new name with one line per block. In the list, put that name in double quotes so its line breaks stay inside it. Only captions and marker notes can take a line break; any other row shows the problem `Name cannot have line breaks`. See also [Main Window › Captions](/user-guide/main-window/#captions).

### Order

Shown for In Order. The order the rows take the lines in: File Order <span class="md-badge">Default</span>, as they are listed, or Timeline Order, as they play. Rows that never play on a timeline follow, in list order. See also [Number Sequence › Order](/user-guide/operations/number-sequence/#order).

### Restart for each project

Shown for In Order. Off <span class="md-badge">Default</span>. When on, each project starts again from the first line of the list. Rows outside a project are counted once per document.

### Case sensitive

Shown for Pairs. Off <span class="md-badge">Default</span>. When off, `room tone` also matches `Room tone`. When on, old names must match letter case exactly.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! info "Info"
    With In Order, only the rows this card changes take a line: selected, visible, inside Applies to, and matching Only when. A row left out does not use up a line.

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### In Order

#### One name per line

List `In Order` · Names `A`, `B`, `C` (one per line)

| Current Name | New Name |
|--------------|----------|
| `Wide` | `A` |
| `Close` | `B` |
| `Insert` | `C` |

#### A short list

List `In Order` · Names `A`, `B`

| Current Name | New Name |
|--------------|----------|
| `Marker 1` | `A` |
| `Marker 2` | `B` |
| `Marker 3` | `Marker 3` · No list entry |

The list ran out. No list entry is a note, not a problem.

#### Restart in each project

List `In Order` · Names `A`, `B`, `C` · `Restart for each project` on

| Project | Current Name | New Name |
|---------|--------------|----------|
| Scene_01 | `Wide` | `A` |
| Scene_01 | `CU` | `B` |
| Scene_02 | `Wide` | `A` |

With it off, Scene_02's first row would take `C`.

### Pairs

#### Rename one name

List `Pairs` · Names `Scene12_Wide_TEMP → Scene12_Wide_FINAL`

| Current Name | New Name |
|--------------|----------|
| `Scene12_Wide_TEMP` | `Scene12_Wide_FINAL` |

A comma, tab, semicolon, or `->` works in place of `→`.

#### Every row with that name

List `Pairs` · Names `Room tone → RT`

| Current Name | New Name |
|--------------|----------|
| `Room tone` | `RT` |
| `Room tone` | `RT` |
| `Footsteps` | `Footsteps` |

!!! info "Info"
    A pair matches the whole name, not part of it. To change `TEMP` inside `Scene_TEMP`, use [Find & Replace](/user-guide/operations/find-replace).

#### Letter case

List `Pairs` · Names `room tone → RT`

| Case sensitive | Current Name | New Name |
|----------------|--------------|----------|
| Off | `Room tone` | `RT` |
| On | `Room tone` | `Room tone` |

#### Names are literal

List `Pairs` · Names `Wide → [Scene] [Name]`

| Current Name | New Name |
|--------------|----------|
| `Wide` | `[Scene] [Name]` |

Brackets in a list are ordinary characters, never tags.

### Exported Current Names

#### Round trip through a spreadsheet

```mermaid
flowchart LR
    Export["Export<br/>Current Names"] --> Sheet["Edit New Name<br/>in a spreadsheet"]
    Sheet --> Import["Import on a<br/>From List card"]
    Import --> Match{"ID and<br/>Current Name<br/>still match?"}
    Match -- "Yes" --> Renamed["Row gets<br/>the New Name"]
    Match -- "No" --> Left["Line left<br/>unchanged"]
```

1. Choose `File` → `Export Current Names…` and open the CSV in Numbers or Excel.
2. Edit only the New Name column.
3. On a From List card, choose `Import…` and pick the file (List `Automatic` or Exported Current Names).

| ID | Current Name | New Name (edited) | Result |
|----|--------------|-------------------|--------|
| `1:204:marker` | `Room tone` | `Room tone 1` | `Room tone 1` |
| `1:212:marker` | `Room tone` | `Room tone 2` | `Room tone 2` |
| `1:219:marker` | `Room tone` | `Room tone 3` | `Room tone 3` |

Rows with the same name get different new names, because each line is matched by its ID. A row renamed by hand since the export is left alone, and so is a list made from another document.

### Edge cases

#### Empty list, or card off

An empty list, or a card that is switched off, changes nothing and shows no notes.

### In the stack

#### Pairs after Find & Replace

Card 1, [Find & Replace](/user-guide/operations/find-replace): Find `Room` · Replace `Ambient` · Card 2: List `Pairs` · Names `Ambient tone → AMB`

| Current Name | After card 1 | New Name |
|--------------|--------------|----------|
| `Room tone` | `Ambient tone` | `AMB` |

Pairs match the name the cards above left, not the name in the file.

### With Applies to and Only when

#### Marker names that mention room tone

Applies to `Marker Names` · Only when `nm:room` · List `In Order` · Names `First`, `Second`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker | `Room tone` | `First` |
| Clip | `Room tone` | `Room tone` |
| Marker | `Room tone 2` | `Second` |

Rows the card does not change do not use up a line.

#### Chapter markers only

Applies to `Marker Names` · Only when `mk:chapter` · List `In Order` · Names `CH-A`, `CH-B`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Chapter marker | `Intro` | `CH-A` |
| Standard marker | `Sting` | `Sting` |
| Chapter marker | `Act 2` | `CH-B` |

#### Every marker except chapters

Applies to `Marker Names` · Only when `-mk:chapter` · List `In Order` · Names `M-01`, `M-02`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Standard marker | `Sting` | `M-01` |
| Chapter marker | `Intro` | `Intro` |
| To Do marker | `Fix gate` | `M-02` |

#### Clips on one roll

Applies to `Clips` · Only when `cl:A001_C002` · List `Pairs` · Names `TEMP → FINAL`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Clip A001_C002 | `TEMP` | `FINAL` |
| Marker on A001_C002 | `TEMP` | `TEMP` |

#### Temp-style names, ignoring case

Only when `nm:temp|tmp` · List `Pairs` · Names `wide temp → Wide Final`

| Current Name | New Name |
|--------------|----------|
| `Wide TEMP` | `Wide Final` |
| `Wide FINAL` | `Wide FINAL` |

#### One camera on one day

Applies to `Clips` · Only when `ev:Day 03 cm:Alexa` · List `In Order` · Names `Alexa_A`, `Alexa_B`

| Row | Event, Camera Name | Current Name | New Name |
|-----|--------------------|--------------|----------|
| Clip | `Day 03`, `Alexa` | `Wide` | `Alexa_A` |
| Clip | `Day 03`, `Venice` | `Wide` | `Wide` |
| Clip | `Day 03`, `Alexa` | `CU` | `Alexa_B` |

#### Dialogue captions in timeline order

Applies to `Captions` · Only when `rl:dialogue in:timeline` · List `In Order` · Order `Timeline Order` · Names `DX-01`, `DX-02`

| Row | Plays at | Current Name | New Name |
|-----|----------|--------------|----------|
| Dialogue caption | `00:00:10:00` | `Line 2` | `DX-02` |
| Narration caption | `00:00:04:00` | `Intro` | `Intro` |
| Dialogue caption | `00:00:02:00` | `Line 1` | `DX-01` |

A caption counts as one row, however many lines it has.

#### Fill empty Reel fields

Show empty Info fields with `st:empty` in [Search](/user-guide/search).

Applies to `Metadata` · Only when `kd:reel st:empty` · List `In Order` · Names `A001`, `A002`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Reel (empty) | *(empty)* | `A001` |
| Scene (empty) | *(empty)* | *(empty)* |
| Reel (empty) | *(empty)* | `A002` |

!!! guide "[Using From List](/in-action/using-from-list/)"
