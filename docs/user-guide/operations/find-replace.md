---
title: "Find & Replace"
icon: octicons/arrow-switch-24
---
# Find & Replace

Find a piece of text in the current name and replace it. The replacement field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Find** | The text to look for |
| **Replace** | What to put instead — text and optional [Metadata Tags](/user-guide/metadata-tags) |
| **Occurrence** | First, Last, or All matches in the name |
| **Case Sensitive** | When on, `Take` will not match `take` |

## How it runs in the stack

Find & Replace sees the name produced by the cards above it. `[Name]` inside the replacement is that same in-progress name — useful when you want to wrap or reshape what you just found.

## Examples

### Simple swap

| | |
|--|--|
| Current Name | `Scene12_Wide_TEMP` |
| Find | `TEMP` |
| Replace | `FINAL` |
| Occurrence | All |
| **New Name** | `Scene12_Wide_FINAL` |

### First match only

| | |
|--|--|
| Current Name | `take_take_take` |
| Find | `take` |
| Replace | `Take` |
| Occurrence | First |
| Case Sensitive | Off |
| **New Name** | `Take_take_take` |

### Last match only

| | |
|--|--|
| Current Name | `A_B_A` |
| Find | `A` |
| Replace | `X` |
| Occurrence | Last |
| **New Name** | `A_B_X` |

### Replacement with a tag

| | |
|--|--|
| Current Name | `TEMP` |
| Clip Name | `A001_C002` |
| Find | `TEMP` |
| Replace | `[Clip Name]` |
| **New Name** | `A001_C002` |

### Wrap the current name

Put a Find & Replace **above** other cards, or use Replace with `[Name]` after a Find that matches the whole name. For a full rebuild, [Rename To](/user-guide/operations/rename-to) is often clearer.

!!! info "Info"
    If Find text is not in the name, the card does nothing for that row. Missing tags in Replace only matter when Find would have matched — see [Metadata Tags](/user-guide/metadata-tags/#missing-tags).

!!! info "Info"
    Use [Applies to](/user-guide/operations/#applies-to) when you only want this card on Marker Names, Clips, or another kind subset.
