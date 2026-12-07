---
title: "Suffix"
icon: octicons/move-to-end-24
---
# Suffix

Add text at the **end** of the name. The field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Suffix** | Text and optional tags appended after the current name |

## Examples

### Fixed suffix

| | |
|--|--|
| Current Name | `Wide` |
| Suffix | `_v2` |
| **New Name** | `Wide_v2` |

### Marker type as suffix

| | |
|--|--|
| Current Name | `Pickup audio` |
| Marker Type | `To Do` |
| Suffix | ` ([Marker Type])` |
| **New Name** | `Pickup audio (To Do)` |

### Timecode stamp

| | |
|--|--|
| Current Name | `Reaction` |
| Timecode | `01:02:15:08` |
| Suffix | ` @[Timecode]` |
| **New Name** | `Reaction @01:02:15:08` |

!!! info "Info"
    If a Metadata Tag has no value for a row, Suffix leaves that row unchanged and shows a grey note. See [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

!!! info "Info"
    For a full rebuild such as `[Clip Name]_[Name]_[Marker Type]`, [Rename To](/user-guide/operations/rename-to) is often clearer than stacking Prefix and Suffix.

!!! guide "[Prefix](/user-guide/operations/prefix) · [Metadata Tags](/user-guide/metadata-tags)"
