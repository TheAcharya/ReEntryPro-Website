---
title: "Prefix"
icon: octicons/move-to-start-24
---
# Prefix

Add text at the **start** of the name. The field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Prefix** | Text and optional tags inserted before the current name |

## Examples

### Fixed prefix

| | |
|--|--|
| Current Name | `Wide` |
| Prefix | `Sc12_` |
| **New Name** | `Sc12_Wide` |

### Clip name as prefix

| | |
|--|--|
| Current Name | `Pickup` |
| Clip Name | `A001_C004` |
| Prefix | `[Clip Name]_` |
| **New Name** | `A001_C004_Pickup` |

### Project and separator

| | |
|--|--|
| Current Name | `OTS` |
| Project | `Scene_09` |
| Prefix | `[Project]-` |
| **New Name** | `Scene_09-OTS` |

!!! info "Info"
    If a Metadata Tag has no value for a row, Prefix leaves that row unchanged and shows a grey note such as **No Project**. See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

!!! info "Info"
    Prefix runs on the name produced by the cards above it. Put Change Case or Trim higher in the stack when you want those to run first.

!!! guide "[Suffix](/user-guide/operations/suffix) · [Metadata Tags](/user-guide/metadata-tags)"
