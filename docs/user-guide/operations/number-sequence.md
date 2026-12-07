---
title: "Number Sequence"
icon: octicons/list-ordered-24
---
# Number Sequence

Add a running number before or after the name — padding, step, separator, order, and optional restart per project.

## Parameters

| Field | What it does |
|-------|----------------|
| **Use original names** | On <span class="md-badge">Default</span>: number the current name. Off: number a **base name** instead |
| **Base name** | Text and [Metadata Tags](/user-guide/metadata-tags) used when Use original names is off |
| **Start** | First number (default `1`) |
| **Step** | How much each number increases (1–1000; default `1`). Step `10` with padding `3` gives `010`, `020`, `030` |
| **Padding** | Minimum digit width (1–12; default `2`) |
| **Separator** | Space, Hyphen (`-`), Underscore (`_`), Period (`.`), or None |
| **Location** | Before name or After name |
| **Order** | [File Order](#file-order-vs-timeline-order) or Timeline Order |
| **Restart for each project** | When on, numbering starts again inside each project |

## File Order vs Timeline Order

| Order | Behaviour |
|-------|-----------|
| **File Order** <span class="md-badge">Default</span> | The order rows appear in the list |
| **Timeline Order** | The order rows play on their project's timeline. Rows with no play time (project rows, many browser items, and similar) follow afterwards in list order |

!!! info "Info"
    Only selected, visible rows inside this card's [Applies to](/user-guide/operations/#applies-to) receive numbers. Rows that cannot be renamed (for example a locked caption) are skipped and do not consume a number.

## Restart for each project

When **Restart for each project** is on, each project in each document gets its own sequence from Start. Rows outside a project (project rows themselves, browser clips) count once per document.

## Examples

### Simple suffix numbers

Included rows: `Wide`, `OTS`, `CU`

| Setting | Value |
|---------|--------|
| Use original names | On |
| Start | 1 |
| Step | 1 |
| Padding | 2 |
| Separator | Underscore |
| Location | After name |

| Current Name | New Name |
|--------------|----------|
| `Wide` | `Wide_01` |
| `OTS` | `OTS_02` |
| `CU` | `CU_03` |

### Prefix with step 10

| Setting | Value |
|---------|--------|
| Location | Before name |
| Start | 10 |
| Step | 10 |
| Padding | 3 |
| Separator | Hyphen |

| Current Name | New Name |
|--------------|----------|
| `Wide` | `010-Wide` |
| `OTS` | `020-OTS` |

### Base name instead of original

| Setting | Value |
|---------|--------|
| Use original names | Off |
| Base name | `Shot` |
| Location | Before name |
| Separator | Space |
| Padding | 2 |

| Current Name (ignored for the stem) | New Name |
|-------------------------------------|----------|
| `Wide` | `01 Shot` |
| `OTS` | `02 Shot` |

### Base name with a tag

| Setting | Value |
|---------|--------|
| Use original names | Off |
| Base name | `[Project]` |
| Location | After name |
| Separator | Space |

If Project is `Scene_12`:

| New Name |
|----------|
| `Scene_12 01` |
| `Scene_12 02` |

### Restart per project

Two projects, markers selected in each:

| Project | Marker | New Name (Start 1, padding 2, after, space) |
|---------|--------|-----------------------------------------------|
| Scene_01 | `Wide` | `Wide 01` |
| Scene_01 | `CU` | `CU 02` |
| Scene_02 | `Wide` | `Wide 01` |
| Scene_02 | `OTS` | `OTS 02` |

Without restart, Scene_02 would continue `03`, `04`.

!!! info "Info"
    If the base name has a missing Metadata Tag for a row, that row is left unchanged for this card. See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

!!! guide "[Operations](/user-guide/operations) · [Metadata Tags](/user-guide/metadata-tags)"
