---
title: "Prefix"
icon: octicons/move-to-start-24
---
# Prefix

![Prefix](/assets/rp-operations-05.png)
/// caption
Prefix
///

Add text at the **start** of the name. The field accepts plain text, [Metadata Tags](/user-guide/metadata-tags), or both.

## Parameters

| Field | What it does |
|-------|----------------|
| **Prefix** | Text and optional tags inserted before the current name |

!!! info "Info"
    Prefix runs on the name left by cards **above** it. Put [Change Case](/user-guide/operations/change-case) or [Trim](/user-guide/operations/trim) higher when those should run on the original spelling first.

!!! guide "[Using Prefix](/in-action/using-prefix.md/)"

<hr>

## Examples

### Fixed prefix

Suppose the Current Name is `Wide`. Type `Sc12_` into the **Prefix** field. The New Name becomes `Sc12_Wide`.

!!! info "Info"
    Fixed text is always literal — including `$1`, brackets, and spaces. It is never interpreted as a capture from [Regular Expression](/user-guide/operations/regular-expression).

### Clip name as prefix

Suppose the Current Name is `Pickup` and that row’s Clip Name is `A001_C004`. Insert the `Clip Name` Metadata Tag into **Prefix**, then type `_` after it. The New Name becomes `A001_C004_Pickup`.

!!! info "Info"
    Tags read each row’s own metadata (`Clip Name`, `Project`, etc.) — not another row’s preview. See [Metadata Tags](/user-guide/metadata-tags).

### Project and separator

Suppose the Current Name is `OTS` and the Project is `Scene_09`. Insert the `Project` Metadata Tag into **Prefix**, then type `-` after it. The New Name becomes `Scene_09-OTS`.

### Draft label

Suppose the Current Name is `Interview`. Type `Draft ` (including the trailing space) into **Prefix**. The New Name becomes `Draft Interview`.

!!! info "Info"
    Spaces you type in **Prefix** are kept — useful for readable labels. For a separator-only stem, [Rename To](/user-guide/operations/rename-to) can be clearer than Prefix plus [Suffix](/user-guide/operations/suffix).

### Empty prefix

Suppose the Current Name is `Interview` and the **Prefix** field is empty. The card adds nothing, so the New Name stays `Interview`.

### Typed brackets stay literal

Anything you type is ordinary text — it is never turned into a Metadata Tag. Suppose the Current Name is `Take`. If you type `$1 ` into **Prefix**, the New Name is `$1 Take`. If you type `[MUSIC]_`, those brackets stay literal characters in the name.

!!! info "Info"
    Only chips inserted from the tag picker become Metadata Tags — typed `[Project]` is not the `Project` tag.

### Two Prefix cards in the stack

Cards run from top to bottom, so a later Prefix sits further to the left. Suppose the Current Name is `Take`. Add one Prefix card with `A `, then another below it with `B `. After both run, the New Name is `B A Take`.

!!! info "Info"
    Stack order matters: the **lower** card’s prefix is outermost. Mirror with two [Suffix](/user-guide/operations/suffix) cards for trailing segments in reverse order.

### Missing tag

Suppose the Current Name is `Wide` and the row has no Project. If **Prefix** uses the `Project` tag followed by `-`, the card cannot build a complete prefix. The New Name stays `Wide`, and a grey note such as **No Project** appears under it.

!!! info "Info"
    If any required tag is missing, Prefix leaves the row unchanged — see [Metadata Tags](/user-guide/metadata-tags/#missing-tags). For empty Scene rows, `-sc:*` on **Only when** targets rows without a scene value.

### Stack: chapter and to-do prefixes (Only when)

Suppose selected markers include Chapter row `Intro` and To Do row `Fix gate`. Leave **Applies to** on All Items for both cards. On the **top** Prefix card, type `CH – ` into **Prefix** and set **Only when** to `mk:chapter`. On the **second** Prefix card below it, type `TODO – ` into **Prefix** and set **Only when** to `mk:todo`. After both run, the New Names become `CH – Intro` and `TODO – Fix gate`. Clips and captions in the same selection keep their Current Names because neither card’s **Only when** matches them.

!!! info "Info"
    Two Prefix cards with different `mk:` filters beat one card when Chapter and To Do need different stems. [Marker Type](/user-guide/operations/marker-type) changes type, not the prefix text.

### Applies to: clips missing a scene value

Suppose clips are named `Wide` and `OTS`, and some have no Scene while others have `13A`. Tick **Clips** under **Applies to**, set **Only when** to `-sc:*`, and type `NO-SCENE_` into **Prefix**. Only clips with an empty Scene get the prefix (`NO-SCENE_Wide`); clips with a scene and all non-clip rows pass through unchanged.

!!! info "Info"
    `-sc:*` means “no Scene value”. To fill the empty Scene field itself rather than rename the clip, list the empty Metadata rows with `st:empty` in [Search](/user-guide/search).

### Only when: markers on the timeline

Suppose browser clips are named `A001_C002` and timeline markers are named `Pickup`. Set **Only when** to `in:timeline kd:marker`, type `TL_` into **Prefix**, and leave **Applies to** on All Items. Timeline marker New Names become `TL_Pickup`; browser clips and project rows are unchanged.

!!! info "Info"
    `in:timeline` and `in:browser` distinguish where the row lives — same Current Name on a browser clip and a timeline marker can get different prefixes.

### Only when: exclude chapter markers

Suppose markers mix Chapter `Part 1` and Standard `Sting`. Set **Only when** to `kd:marker -mk:chapter`, type `M_` into **Prefix**, and leave **Applies to** ticked for **Marker Names** only. Standard and To Do markers become `M_Sting` (and similar); Chapter markers are filtered out by **Only when** and keep `Part 1`.

!!! info "Info"
    Ticking **Marker Names** under [Applies to](/user-guide/operations/#applies-to) stops clip and caption rows from gaining `M_` even when they are selected.

### Applies to Metadata with Only when: empty Reel

Press ++cmd+9++ (or leave All Items) so empty Info fields can appear, and put `st:empty` in Search if those rows are hidden. Tick **Metadata** under **Applies to**, set **Only when** to `kd:reel st:empty`, and type `TBD_` into **Prefix**. Empty Reel Metadata rows become `TBD_` (or `TBD_` plus whatever Current Name the empty field shows); Scene and Take Metadata rows, and non-empty Reel values, are left alone.

!!! info "Info"
    Metadata row names reflect the Info field — prefixing an empty Reel is how you flag placeholders before fill-in. Saved operations keep **Only when**; Search does not.

### Only when: camera name on browser clips

Suppose browser clips include `Wide` shot on Camera Name `Alexa` and `Wide` on another camera. Tick **Clips** under **Applies to**, set **Only when** to `cm:Alexa in:browser`, and type `ALX_` into **Prefix**. Matching browser clips become `ALX_Wide`; timeline instances and clips on other cameras keep their Current Names.

!!! info "Info"
    `cm:` is the clip's Camera Name (its own, otherwise its media file's) — duplicate `Wide` labels split by camera without renaming every wide shot in the project.

!!! guide "[Suffix](/user-guide/operations/suffix) · [Metadata Tags](/user-guide/metadata-tags)"
