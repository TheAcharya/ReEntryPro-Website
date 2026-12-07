---
title: "Regular Expression"
icon: octicons/code-24
---
# Regular Expression

Match names with a regular expression and rewrite the match. Captures use `$1`, `$2`, and so on — not `\1`.

## Parameters

| Field | What it does |
|-------|----------------|
| **Pattern** | The regular expression |
| **Replacement** | Replacement text; `$1` inserts the first capture group |
| **Case Sensitive** | When off, matching ignores letter case |

## Examples

### Strip a trailing take number

| | |
|--|--|
| Current Name | `WideShot_Take03` |
| Pattern | `_Take\d+$` |
| Replacement | _(empty)_ |
| **New Name** | `WideShot` |

### Swap two parts

| | |
|--|--|
| Current Name | `Scene12_Wide` |
| Pattern | `^(Scene\d+)_(.+)$` |
| Replacement | `$2-$1` |
| **New Name** | `Wide-Scene12` |

### Normalise spaced takes

| | |
|--|--|
| Current Name | `CU take 7` |
| Pattern | `(?i)take\s*(\d+)` |
| Replacement | `Take_$1` |
| Case Sensitive | Off |
| **New Name** | `CU Take_7` |

### Keep only the clip roll prefix

| | |
|--|--|
| Current Name | `A001_C002_Misc_Notes` |
| Pattern | `^(A\d+_C\d+).*$` |
| Replacement | `$1` |
| **New Name** | `A001_C002` |

!!! info "Info"
    An invalid pattern marks matching rows as problems and blocks Apply for those rows until you fix the pattern. The problems sheet lists them.

!!! info "Info"
    Regular Expression does not use [Metadata Tags](/user-guide/metadata-tags). For tag-aware rebuilding, use [Rename To](/user-guide/operations/rename-to) or Find & Replace's replacement field.

!!! guide "[Operations](/user-guide/operations)"
