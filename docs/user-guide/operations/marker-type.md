---
title: "Marker Type"
icon: octicons/bookmark-24
---
# Marker Type

Change a marker's **type** in Final Cut Pro — Standard, To Do, Completed, or Chapter — without changing its name. Marker notes and every other kind of row are left alone.

## Parameters

| Field | What it does |
|-------|----------------|
| **From** | Which markers this card touches: Any Type, Standard, To Do, Completed, or Chapter |
| **To** | The type they become: Standard, To Do, Completed, or Chapter |

Cards run in stack order, so a later Marker Type card sees an earlier card's result.

## Marker types

| Type | Meaning in Final Cut Pro |
|------|---------------------------|
| **Standard** | Ordinary marker |
| **To Do** | Incomplete to-do marker |
| **Completed** | Completed to-do marker |
| **Chapter** | Chapter marker |

## Examples

### Complete every To Do

| From | To |
|------|----|
| To Do | Completed |

Every selected, visible To Do marker name becomes Completed. Names stay the same; the New Name column shows a green **To Do → Completed** line.

### Promote Standard markers to Chapter

| From | To |
|------|----|
| Standard | Chapter |

### Two cards in sequence

1. From **Any Type** → **To Do** (everything becomes To Do first)
2. From **To Do** → **Completed** (those become Completed)

!!! info "Info"
    Marker Type has no [Applies to](/user-guide/operations/#applies-to) field. Narrow the list with the kind filter (`Marker Names`), Search (`kd:marker`, `mk:todo`), and selection instead.

!!! info "Info"
    There is no poster-frame control. Turning a marker into a Chapter leaves Final Cut Pro's default poster behaviour. Leaving Chapter drops any custom poster that was set. A Chapter that stays a Chapter keeps its poster.

!!! info "Info"
    A few unusual markers cannot change type. Those rows show as a problem only if a Marker Type card would try to change them. You can still rename their **names** with other cards.

!!! info "Info"
    Hidden markers outside a clip's used range stay out of the list unless Search includes `st:hidden`.

!!! guide "[Operations](/user-guide/operations) · [Search](/user-guide/search)"
