---
title: "Rename To"
icon: octicons/pencil-24
---
# Rename To

Build the **whole** new name from text and [Metadata Tags](/user-guide/metadata-tags). The card starts as `[Name]` — the name as the cards above left it — so you can extend it or replace it entirely.

## Parameters

| Field | What it does |
|-------|----------------|
| **Rename To** | The complete new name: text and Metadata Tags |

## When to use it

Use Rename To when Prefix and Suffix would fight each other, or when the new name should follow a pattern such as `[Project]_[Clip Name]_[Name]`.

## Examples

### Keep the name, add structure

| | |
|--|--|
| Current Name | `Wide` |
| Project | `Sc12` |
| Clip Name | `A002_C001` |
| Rename To | `[Project]_[Clip Name]_[Name]` |
| **New Name** | `Sc12_A002_C001_Wide` |

### Replace with clip and marker type

| | |
|--|--|
| Current Name | `TODO fix audio` |
| Clip Name | `Broll_Park` |
| Marker Type | `To Do` |
| Rename To | `[Clip Name] · [Marker Type]` |
| **New Name** | `Broll_Park · To Do` |

### Original name preserved in the pattern

| | |
|--|--|
| Current Name (after earlier cards) | `WIDE` |
| Original Name (at open) | `wide_shot` |
| Rename To | `[Original Name] ([Name])` |
| **New Name** | `wide_shot (WIDE)` |

### Caption language in the name

| | |
|--|--|
| Current Name | `Hello there` |
| Caption Language | `English` |
| Caption Format | `ITT` |
| Rename To | `[Caption Format]-[Caption Language]: [Name]` |
| **New Name** | `ITT-English: Hello there` |

!!! info "Info"
    `[Name]` is the name after the cards above this one. Every other tag reads this row's own details (as opened, plus any earlier Applies) — never another row's preview.

!!! info "Info"
    If any Metadata Tag is missing for a row, Rename To leaves that row unchanged. See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

!!! guide "[Metadata Tags](/user-guide/metadata-tags) · [Operations](/user-guide/operations)"
