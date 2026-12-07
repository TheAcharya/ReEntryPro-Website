---
title: "Change Case"
icon: octicons/typography-24
---
# Change Case

Change the letter case of the whole name.

## Parameters

| Option | Result |
|--------|--------|
| **UPPERCASE** | Every letter upper case |
| **lowercase** | Every letter lower case <span class="md-badge">Default</span> |
| **Title Case** | Capitalises the first letter of each word; leaves the rest of each word as it is |
| **camelCase** | Words joined with an upper-case letter at each boundary; no spaces |
| **snake_case** | Words joined with underscores; letters lower case |

## Examples

| Current Name | Option | New Name |
|--------------|--------|----------|
| `wide shot v2` | UPPERCASE | `WIDE SHOT V2` |
| `Wide Shot V2` | lowercase | `wide shot v2` |
| `wide shot v2` | Title Case | `Wide Shot V2` |
| `WIDE SHOT` | Title Case | `WIDE SHOT` (rest of each word kept) |
| `wide shot v2` | camelCase | `wideShotV2` |
| `wide shot v2` | snake_case | `wide_shot_v2` |

### Title Case after lowercase

Title Case keeps mid-word capitals. To force a conventional title shape, put **lowercase** above **Title Case** in the stack:

| Step | Name |
|------|------|
| Start | `WIDE SHOT` |
| After lowercase | `wide shot` |
| After Title Case | `Wide Shot` |

!!! info "Info"
    Change Case edits the whole Final Cut name. A period is part of the name, not an extension separator.

!!! guide "[Operations](/user-guide/operations)"
