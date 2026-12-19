---
title: "Marker Type"
icon: octicons/bookmark-24
---
# Marker Type

![Marker Type](/assets/rp-operations-09.png)
/// caption
Marker Type
///

Change a marker's type in Final Cut Pro (Standard, To Do, Completed, or Chapter) without changing its name. Only marker names can change type; notes and every other kind of row are left alone.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [From](#from) | Which markers change, by type: `Any Type` <span class="md-badge">Default</span>, `Standard`, `To Do`, `Completed`, or `Chapter` |
| [To](#to) | The type they become: `Standard`, `To Do`, `Completed` <span class="md-badge">Default</span>, or `Chapter` |
| [Only when](#only-when) | A search a marker must match for the card to change it; empty means every marker |

### From

Which markers the card changes, by their type.

![From](/assets/rp-operations-09-1.png)
/// caption
From
///

| Option | Changes |
|--------|---------|
| Any Type | Every marker it reaches <span class="md-badge">Default</span> |
| Standard | Standard markers only |
| To Do | To Do markers only |
| Completed | Completed markers only |
| Chapter | Chapter markers only |

A marker that is already the To type needs no change and is left as it is.

### To

The type those markers become.

![To](/assets/rp-operations-09-2.png)
/// caption
To
///

| Option | Becomes |
|--------|---------|
| Standard | A standard marker |
| To Do | A to-do marker, not yet done |
| Completed | A to-do marker marked done <span class="md-badge">Default</span> |
| Chapter | A chapter marker |

!!! info "Info"
    A marker that becomes a Chapter uses Final Cut Pro's default poster frame; ReEntry Pro has no poster frame setting. A Chapter marker that changes to another type loses any poster frame that was set. A Chapter that stays a Chapter keeps it.

!!! warning "Warning"
    A few unusual markers cannot change type, such as one Final Cut Pro did not write as a single self-closing tag. Such a row shows a problem only when this card would change it. Its name can still be changed by the other cards. Final Cut Pro's hidden clip markers are never changed.

!!! warning "Warning"
    When the only change is Standard to To Do, Final Cut Pro may skip it when the copy goes back into the library it came from. Use `Send to Final Cut Pro as New Copy` (++option+shift+cmd+s++, or hold ++option++ and click Send) to bring it in as a new event beside the original. See also [Troubleshooting › Changes do not come back into Final Cut Pro](/troubleshooting/#changes-do-not-come-back-into-final-cut-pro).

### Only when

A search that a marker must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:todo` or `cl:A001`). Empty means every marker. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! info "Info"
    Marker Type has no Applies to: it only ever changes marker names. Use From to choose by type and Only when for anything else, such as one clip or one project.

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Complete every To Do

From `To Do` · To `Completed`

| Current type | Current Name | New Name |
|--------------|--------------|----------|
| To Do | `Fix colour` | `Fix colour` · `To Do → Completed` |

The name stays the same. The New Name column shows the type change in green before you Apply.

#### Promote Standard markers to Chapter

From `Standard` · To `Chapter`

| Current type | Current Name | New type |
|--------------|--------------|----------|
| Standard | `Act 1` | Chapter |
| To Do | `Fix gate` | To Do |
| Chapter | `Intro` | Chapter |

Only Standard markers match From.

#### Any type to Completed

From `Any Type` · To `Completed`

| Current type | New type |
|--------------|----------|
| Standard | Completed |
| To Do | Completed |
| Chapter | Completed |
| Completed | Completed (unchanged) |

Clips, captions, and every other kind of row are never touched.

### In the stack

#### Two Marker Type cards

Card 1: From `To Do` · To `Completed` · Card 2: From `Completed` · To `Chapter`

| Current type | After card 1 | New type |
|--------------|--------------|----------|
| To Do | Completed | Chapter |

The lower card sees the type the upper card left. In the other order, card 2 would find no Completed marker to change.

#### Rename and change type together

Card 1, [Suffix](/user-guide/operations/suffix): Suffix `␣✓` (`␣` marks a space) · Card 2: From `To Do` · To `Completed`

| Current type | Current Name | New Name |
|--------------|--------------|----------|
| To Do | `Fix colour` | `Fix colour ✓` · `To Do → Completed` |

One Apply changes both the name and the type.

#### Suffix and type for To Do markers only

Card 1, [Suffix](/user-guide/operations/suffix): Suffix `␣(done)` · Only when `mk:todo` · Card 2: From `To Do` · To `Completed` · Only when `mk:todo`

| Current type | Current Name | New Name |
|--------------|--------------|----------|
| To Do | `Fix audio` | `Fix audio (done)` · `To Do → Completed` |
| Chapter | `Part 1` | `Part 1` |

### With Only when

#### Chapter markers on a timeline

Only when `in:timeline` · From `Chapter` · To `Standard`

| Where | Current type | New type |
|-------|--------------|----------|
| On a timeline | Chapter | Standard |
| In the browser | Chapter | Chapter |

#### To Do markers on one clip

Only when `cl:Broll_01` · From `To Do` · To `Completed`

| Clip | Current Name | Current type | New type |
|------|--------------|--------------|----------|
| `Broll_01` | `Fix wind` | To Do | Completed |
| `Broll_02` | `Fix gate` | To Do | To Do |

`cl:` matches the clip a marker sits on.

#### Every type except chapters

Only when `-mk:chapter` · From `Any Type` · To `Completed`

| Current type | New type |
|--------------|----------|
| Standard | Completed |
| To Do | Completed |
| Chapter | Chapter |

A `-` before a code leaves out what it matches.

#### One project

Only when `pj:Scene 13` · From `Standard` · To `Chapter`

| Project | Current Name | Current type | New type |
|---------|--------------|--------------|----------|
| Scene 13 | `Beat 1` | Standard | Chapter |
| Scene 09 | `Beat 1` | Standard | Standard |

#### One reel and take

Only when `re:A001 tk:1` · From `To Do` · To `Completed`

| Clip's reel, take | Current Name | Current type | New type |
|-------------------|--------------|--------------|----------|
| `A001`, `1` | `Fix wind` | To Do | Completed |
| `A001`, `2` | `Fix colour` | To Do | To Do |

`re:` and `tk:` read the Info fields of the clip a marker sits on.

#### Markers not yet changed

Only when `-st:applied` · From `Standard` · To `Chapter`

| Changed by an earlier Apply | Current type | New type |
|-----------------------------|--------------|----------|
| No | Standard | Chapter |
| Yes | Standard | Standard |

`st:applied` finds rows changed by an earlier Apply since the file was opened, so a second pass leaves them alone.

#### Hidden markers

Hidden markers are outside the used part of their clip, so Final Cut Pro does not show them. They are not listed, or changed, unless Search includes `st:hidden`.

!!! guide "[Using Marker Type](/in-action/using-marker-type/)"
