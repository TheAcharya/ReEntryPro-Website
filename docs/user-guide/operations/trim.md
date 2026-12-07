---
title: "Trim"
icon: octicons/hourglass-24
---
# Trim

Trim removes part of a name. Choose a **Trim type** on the card; the controls below it change to match.

| Type | Purpose |
|------|---------|
| [Crop](#crop) | Cut at the first place a piece of text is found |
| [Spaces](#spaces) | Strip spaces from the ends or everywhere |
| [Character Range](#character-range) | Remove a span of characters by position |
| [First & Last Character](#first-last-character) | Drop a count of characters from the start, end, or both |
| [Custom Characters](#custom-characters) | Strip a set of characters you specify |

!!! info "Info"
    A new Trim card starts on **Crop**. Reset restores defaults for the **current** type.

## Crop

Crop looks for text in the name and cuts relative to the **first** place it is found. Matching is literal (not a regular expression).

| Side | Keeps |
|------|--------|
| **Before** | Everything in front of the text. The text and everything after it are removed. |
| **After** | Everything up to and including the text. What follows is removed. |

### Examples

| Current Name | Text | Side | New Name |
|--------------|------|------|----------|
| `Interview_BACKUP_v3` | `_BACKUP` | Before | `Interview` |
| `Interview_BACKUP_v3` | `_BACKUP` | After | `Interview_BACKUP` |
| `Scene12` | `x` | Before | `Scene12` (unchanged — text not found) |

!!! info "Info"
    The cut never lands inside a character. If the text is missing, the name is unchanged.

## Spaces

| Position | Effect |
|----------|--------|
| **First** | Remove leading spaces |
| **Last** | Remove trailing spaces |
| **Both** | Remove leading and trailing spaces <span class="md-badge">Default</span> |
| **All** | Remove every space, including in the middle |

### Examples

| Current Name | Position | New Name |
|--------------|----------|----------|
| `  Wide Shot  ` | Both | `Wide Shot` |
| `  Wide Shot  ` | All | `WideShot` |

## Character Range

Removes the characters from **From** through **To**, both included. Positions run from **-250** to **250**.

- `0` is the first character.
- Positive numbers count forward from the start.
- Negative numbers count from the end (`-1` is the last character).

The arrows move one character and stop at the ends. Typing a number can switch ends. A range wholly outside the name removes nothing.

!!! info "Info"
    Always check the New Name preview when From and To count from different ends — some combinations remove nothing.

### Examples

| Current Name | From | To | New Name |
|--------------|------|----|----------|
| `ABCDEF` | 0 | 1 | `CDEF` (removes A and B) |
| `ABCDEF` | -2 | -1 | `ABCD` (removes E and F) |
| `XX_Wide_YY` | 0 | 2 | `Wide_YY` (removes `XX_`) |

Always confirm the result in the New Name column before you Apply.

## First & Last Character

Removes a **count** of characters from the start, the end, or both.

| Position | Effect |
|----------|--------|
| **First** | Drop N characters from the start <span class="md-badge">Default when type chosen</span> |
| **Last** | Drop N characters from the end |
| **Both** | Drop N from the start and N from the end |

### Examples

| Current Name | Count | Position | New Name |
|--------------|-------|----------|----------|
| `xxWideShotyy` | 2 | First | `WideShotyy` |
| `xxWideShotyy` | 2 | Last | `xxWideShot` |
| `xxWideShotyy` | 2 | Both | `WideShot` |

## Custom Characters

Provide a character set (empty means space) and choose where to strip those characters: First, Last, Both, or All.

### Examples

| Current Name | Characters | Position | New Name |
|--------------|------------|----------|----------|
| `__Wide__Shot__` | `_` | Both | `Wide__Shot` |
| `__Wide__Shot__` | `_` | All | `WideShot` |
| `***Cue***` | `*` | All | `Cue` |
| `  Title  ` | _(empty)_ | Both | `Title` |

!!! guide "[Operations](/user-guide/operations)"
