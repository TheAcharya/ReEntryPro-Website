---
title: "Marker Type"
icon: octicons/bookmark-24
---
# Marker Type

![Marker Type](/assets/rp-operations-09.png)
/// caption
Marker Type
///

Change a marker's **type** in Final Cut Pro — Standard, To Do, Completed, or Chapter — without changing its name. Marker notes and every other kind of row are left alone.

## From

![From(/assets/rp-operations-01.png)
/// caption
From
///

Which markers this card touches:

| Option | Meaning |
|--------|---------|
| **Any Type** | Every included editable marker <span class="md-badge">Default</span> |
| **Standard** | Ordinary markers only |
| **To Do** | Incomplete to-do markers only |
| **Completed** | Completed to-do markers only |
| **Chapter** | Chapter markers only |

## To

![To(/assets/rp-operations-02.png)
/// caption
To
///

The type those markers become:

| Option | Meaning |
|--------|---------|
| **Standard** | Ordinary marker |
| **To Do** | Incomplete to-do marker |
| **Completed** | Completed to-do marker <span class="md-badge">Default</span> |
| **Chapter** | Chapter marker |

Cards run in stack order, so a later Marker Type card sees an earlier card's result.

!!! info "Info"
    Marker Type has no [Applies to](/user-guide/operations/#applies-to) field — only marker rows can change type. Narrow with Search (`kd:marker`, `mk:todo`), the kind filter, selection, or [Only when](/user-guide/operations/#only-when) on the card.

!!! guide "[Using Marker Type](/in-action/using-marker-type.md/)"

<hr>

## Examples

### Complete every To Do

Set **From** to To Do and **To** to Completed. Every selected, visible To Do marker becomes Completed. Marker names stay the same; the New Name column shows a green **To Do → Completed** type line so you can preview the change before Apply.

!!! info "Info"
    Names are unchanged — add [Suffix](/user-guide/operations/suffix) above this card when completed markers should gain ` ✓` or similar in the title.

### Promote Standard markers to Chapter

Set **From** to Standard and **To** to Chapter. Only Standard markers are promoted. To Do, Completed, and Chapter markers on the same selection are left alone.

!!! info "Info"
    Turning a marker into Chapter uses Final Cut Pro’s default poster behaviour — there is no poster-frame control in ReEntry Pro. Leaving Chapter drops a custom poster that was set; a Chapter that stays Chapter keeps its poster.

### From filter leaves other types alone

Set **From** to Chapter and **To** to Standard to change Chapter markers only. Or set **From** to To Do and **To** to Completed — a Chapter marker on the same clip stays a Chapter, because it does not match From.

!!! info "Info"
    **From** is a type gate, not a name match — a marker named `Fix` stays Chapter if **From** is To Do and its type is Chapter.

### Any Type → Completed

Set **From** to Any Type and **To** to Completed. Every included editable marker becomes Completed. Non-marker rows are never touched. Markers that are already Completed need no change and stay as they are.

!!! info "Info"
    Clips, captions, and Metadata rows in the selection are always ignored — unlike name cards, there is no **Applies to** tick to include them.

### Two cards in sequence

Cards see each other’s results. Put one Marker Type card From **To Do** → **Completed**, then another below it From **Completed** → **Chapter**. A selected To Do marker ends as Chapter. If you reverse the cards, the To Do may never match the second From, so order matters.

!!! info "Info"
    The lower card sees types after the upper card runs — plan **From** on the second card for the type you expect mid-stack, not the type at open.

### Rename and change type together

Put a Suffix card with ` ✓` above a Marker Type card set From **To Do** → **Completed**. For a Current Name of `Fix colour`, the New Name becomes `Fix colour ✓` and the type line shows **To Do → Completed**. One Apply updates both the name and the marker type.

!!! info "Info"
    Set matching `mk:todo` on **Only when** for both cards when Chapter markers sit in the same selection — see the stack example later on this page.

### Narrow with Only when

Marker Type has no Applies to field. To limit which markers the card sees, set **Only when** to `mk:todo`, or use Search such as `kd:marker mk:todo`. Then set **From** to To Do and **To** to Chapter so only those markers are candidates.

!!! info "Info"
    [Search](/user-guide/search) narrows what you see while editing; **Only when** is what a saved operation remembers. Hidden markers need `st:hidden` in Search to appear — see the note at the end of this page.

### Only when: chapter markers on the timeline

Suppose Chapter marker `Part 1` sits on the timeline and another Chapter marker `Part 2` exists only in the browser. Set **Only when** to `mk:chapter in:timeline`, set **From** to Chapter, and **To** to Standard. Timeline Chapter markers change type; browser Chapter markers and non-marker rows pass through this card unchanged.

!!! info "Info"
    `in:timeline` and `in:browser` split the same Chapter title by where the marker lives — **From** must still be Chapter for demotion to Standard.

### Only when: to-dos on one clip

Suppose clip `Nature_Broll` has To Do markers `Fix wind` and `Fix colour`, and another clip has To Do `Fix gate`. Set **Only when** to `cl:Nature mk:todo`, set **From** to To Do, and **To** to Completed. Only To Do markers on that clip complete; other markers keep their types.

!!! info "Info"
    `cl:` matches clip name; `mk:todo` matches type — together they beat completing every To Do in the project when only one clip should change.

### Only when: exclude chapters when completing

Set **Only when** to `kd:marker -mk:chapter`, set **From** to To Do, and **To** to Completed. To Do markers complete; Chapter markers are never candidates even if **From** would otherwise match their prior type.

!!! info "Info"
    `-mk:chapter` excludes Chapter rows from the card — same pattern as [Suffix](/user-guide/operations/suffix) with `-mk:chapter` when only non-chapter markers get a tick.

### Only when: project-scoped promotion

Suppose Standard markers `Beat 1` and `Beat 2` live in project `Scene 13`, and Standard markers in `Scene 09` should stay Standard. Set **Only when** to `pj:Scene 13 kd:marker`, set **From** to Standard, and **To** to Chapter. Only markers in that project promote; markers elsewhere are unchanged.

!!! info "Info"
    `pj:` scopes by project name — duplicate marker titles in other projects stay Standard when **Only when** names one project.

### Stack: Only when on Suffix and Marker Type

Suppose To Do marker `Fix audio` and Chapter marker `Part 1` are both selected. On a Suffix card, type ` (done)` into **Suffix** and set **Only when** to `mk:todo`. On Marker Type below it, set **Only when** to `mk:todo`, **From** to To Do, and **To** to Completed. The To Do row becomes `Fix audio (done)` with a **To Do → Completed** type line; the Chapter marker’s name and type stay unchanged because neither card’s **Only when** matches it.

!!! info "Info"
    Name cards and Marker Type share **Only when** on one selection — Chapter rows fail the filter before **From** is evaluated, so they keep name and type.

### Only when: take and reel on one roll’s markers

Suppose markers on reel `A001` include To Do `Fix wind` on Take `1` and To Do `Fix colour` on Take `2`. Set **Only when** to `re:A001 tk:1 mk:todo`, set **From** to To Do, and **To** to Completed. Only the Take `1` to-do on that reel completes; Take `2` and markers on other reels keep their types.

!!! info "Info"
    `re:` and `tk:` narrow by clip metadata — identical To Do titles on different takes can complete independently.

### Only when: already-applied markers stay Standard

Suppose some Standard markers were applied earlier (`st:applied`) and others still show as changed. Set **Only when** to `mk:standard -st:applied`, set **From** to Standard, and **To** to Chapter. Only Standard markers that are not yet applied promote; already-applied Standard markers stay Standard for this card.

!!! info "Info"
    `st:applied` means the marker already changed since open — useful for a second pass that should not re-promote markers you already fixed.

### Markers that cannot change type

A few unusual markers (for example ones Final Cut did not write as a self-closing tag) cannot change type. Those rows show as a problem only if this card would try to change them. You can still rename their **names** with Prefix, Suffix, Rename To, and the other name cards.

!!! info "Info"
    When type change is blocked, name cards still run — use [Rename To](/user-guide/operations/rename-to) or [Prefix](/user-guide/operations/prefix) if only the title needed fixing.

!!! info "Info"
    Hidden markers outside a clip's used range stay out of the list unless Search includes `st:hidden`.

!!! guide "[Operations](/user-guide/operations) · [Search](/user-guide/search)"
