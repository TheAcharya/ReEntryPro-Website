---
title: "Change Case"
icon: octicons/typography-24
---
# Change Case

![Change Case](/assets/rp-operations-07.png)
/// caption
Change Case
///

Change the letter case of the whole name: all capitals, all lower case, capitals at the start of each word, or joined camelCase and snake_case.

<hr>

## Parameters

| Parameter | What it does |
|-----------|--------------|
| [Case type](#case-type) | How the letters change: `UPPERCASE`, `lowercase` <span class="md-badge">Default</span>, `Title Case`, `camelCase`, or `snake_case` |
| [Keep capitals](#keep-capitals) | Title Case only: keeps capitals already in a word. Off <span class="md-badge">Default</span> |
| [Applies to](#applies-to) | Which kinds of row the card changes. `All Items` <span class="md-badge">Default</span> |
| [Only when](#only-when) | A search a row must match for the card to change it; empty means every row |

### Case type

How the letters change.

![Case type](/assets/rp-operations-07-1.png)
/// caption
Case type
///

| Option | Result |
|--------|--------|
| [UPPERCASE](#uppercase) | Every letter in capitals |
| [lowercase](#lowercase) | Every letter in lower case <span class="md-badge">Default</span> |
| [Title Case](#title-case) | A capital at the start of each word; the rest of each word in lower case |
| [camelCase](#camelcase) | Words joined, each new word starting with a capital, no spaces |
| [snake_case](#snake_case) | Words joined with underscores, all in lower case |

!!! info "Info"
    Change Case always works on the whole name. To change the case of one word, use [Find & Replace](/user-guide/operations/find-replace) with Match case, or [Regular Expression](/user-guide/operations/regular-expression).

#### UPPERCASE

Every letter becomes a capital, accented letters included. Digits and punctuation stay as they are.

#### lowercase

Every letter becomes lower case, accented letters included.

#### Title Case

The first letter of each word becomes a capital, and the rest of each word becomes lower case, as in Microsoft Word's Capitalize Each Word:

- A word in capitals is changed too (`WIDE SHOT` → `Wide Shot`).
- A hyphen starts a new word (`b-roll` → `B-Roll`); an apostrophe does not (`don't` → `Don't`).
- A word that starts with a digit keeps it (`take 01a` → `Take 01a`).
- Camera names such as `A001_C002` are left alone, and spacing is kept.

!!! info "Info"
    To keep capitals already in a name, such as `BBC` or `iPhone`, turn on [Keep capitals](#keep-capitals).

#### camelCase

The words are joined with no spaces; the first is in lower case and each later word starts with a capital.

#### snake_case

The words are joined with underscores, all in lower case.

#### How words are found

camelCase and snake_case find the words in a name the same way:

- Spaces, hyphens, underscores, full stops, brackets, and other punctuation and symbols separate words, and are dropped.
- A capital after a lower-case letter starts a new word (`wideShot` → wide, Shot).
- A run of capitals is one word, and the word after it starts at its last capital (`HTTPServer` → HTTP, Server).
- An apostrophe is dropped without splitting the word (`don't` → dont).
- Digits, accented letters, and emoji stay with their word (`v2`, `01a`, `café`).

!!! info "Info"
    On a caption or note with several lines, camelCase and snake_case join the words of each line on its own and keep the line breaks.

### Keep capitals

Shown for Title Case. Off <span class="md-badge">Default</span> lowers the rest of each word. On leaves every letter after the first as it is, so capitals already in a word stay: `BBC interview` becomes `BBC Interview`, and a word in capitals stays in capitals.

### Applies to

Which kinds of row this card changes: All Items <span class="md-badge">Default</span>, or any set of kinds you tick. It only narrows: the card never reaches a row the selection, the Filter, or Search leaves out. See also [Operations › Applies to](/user-guide/operations/#applies-to).

### Only when

A search that a row must match for this card to change it, written like the list's [Search](/user-guide/search) (for example `mk:chapter` or `sc:*`). Empty means every row. It reads each row as it is before the cards run. See also [Operations › Only when](/user-guide/operations/#only-when).

!!! warning "Back up first"
    Before you import a renamed copy into Final Cut Pro, back up your library, for example by duplicating it in Finder while Final Cut Pro is closed. **ReEntry Pro** never changes the file you open or your library, but choosing Replace in Final Cut Pro overwrites items in your library. `Send to Final Cut Pro as New Copy` leaves the original untouched. **ReEntry Pro** is provided as is, as the [Licence](/licence) explains, so please keep a backup of work you cannot afford to lose.

<hr>

## Examples

### Basic

#### Every case type

| Case type | Current Name | New Name |
|-----------|--------------|----------|
| UPPERCASE | `wide shot v2` | `WIDE SHOT V2` |
| lowercase | `Wide Shot V2` | `wide shot v2` |
| Title Case | `wide shot v2` | `Wide Shot V2` |
| camelCase | `wide shot v2` | `wideShotV2` |
| snake_case | `wide shot v2` | `wide_shot_v2` |

#### Accented letters

| Case type | Current Name | New Name |
|-----------|--------------|----------|
| UPPERCASE | `Café` | `CAFÉ` |
| lowercase | `CAFÉ` | `café` |

### Title Case

#### Names in capitals

Case type `Title Case`

| Current Name | New Name |
|--------------|----------|
| `WIDE SHOT` | `Wide Shot` |
| `BBC interview` | `Bbc Interview` |
| `iPhone clip` | `Iphone Clip` |
| `A001_C002` | `A001_C002` |

#### Keep capitals

Case type `Title Case` · `Keep capitals` on

| Current Name | New Name |
|--------------|----------|
| `WIDE SHOT` | `WIDE SHOT` |
| `BBC interview` | `BBC Interview` |
| `iPhone clip` | `IPhone Clip` |
| `A001_C002` | `A001_C002` |

Capitals already in a word are kept.

#### Hyphens, apostrophes, digits, and spaces

Case type `Title Case`

| Current Name | New Name |
|--------------|----------|
| `b-roll` | `B-Roll` |
| `don't stop` | `Don't Stop` |
| `take 01a` | `Take 01a` |
| `␣␣two␣␣spaces␣` | `␣␣Two␣␣Spaces␣` |

`␣` marks a space.

### camelCase and snake_case

#### Mixed separators

| Case type | Current Name | New Name |
|-----------|--------------|----------|
| camelCase | `hello-world_name.v2` | `helloWorldNameV2` |
| camelCase | `Hello` | `hello` |
| snake_case | `Hello-World.Name` | `hello_world_name` |
| snake_case | `myClip` | `my_clip` |
| snake_case | `__Hello__` | `hello` |

#### Words already joined, and punctuation

| Case type | Current Name | New Name |
|-----------|--------------|----------|
| camelCase | `WideShot two` | `wideShotTwo` |
| camelCase | `HTTP server` | `httpServer` |
| camelCase | `Shot (A)` | `shotA` |
| snake_case | `HTTPServer` | `http_server` |
| snake_case | `Fish & Chips` | `fish_chips` |
| snake_case | `don't stop` | `dont_stop` |

### With Applies to and Only when

#### Marker names only

Applies to `Marker Names` · Case type `snake_case`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Marker | `Fix COLOUR` | `fix_colour` |
| Clip | `Fix COLOUR` | `Fix COLOUR` |

#### One scene

Only when `sc:13A` · Case type `Title Case`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | `13A` | `wide shot` | `Wide Shot` |
| Clip | `14B` | `wide shot` | `wide shot` |

`sc:13A` reads the Scene Info field, not the letters in the name.

#### English captions

Applies to `Captions` · Only when `lg:english` · Case type `UPPERCASE`

| Row | Language | Current Name | New Name |
|-----|----------|--------------|----------|
| Caption | English | `Hello there` | `HELLO THERE` |
| Caption | French | `Bonjour` | `Bonjour` |

#### Clips that have a scene

Applies to `Clips` · Only when `sc:*` · Case type `lowercase`

| Row | Scene | Current Name | New Name |
|-----|-------|--------------|----------|
| Clip | `13A` | `WIDE` | `wide` |
| Clip | *(none)* | `WIDE` | `WIDE` |

#### Hidden markers

Show hidden markers with `st:hidden` in [Search](/user-guide/search).

Only when `st:hidden kd:marker` · Case type `UPPERCASE`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Hidden marker | `sting` | `STING` |
| Marker | `sting` | `sting` |

Hidden markers are outside the used part of their clip, so Final Cut Pro does not show them. Search lists them; Only when decides which rows the card changes.

#### Multicam clips in the browser

Applies to `Multicam` · Only when `in:browser -kd:angle` · Case type `snake_case`

| Row | Current Name | New Name |
|-----|--------------|----------|
| Multicam clip in the browser | `Interview Day 1` | `interview_day_1` |
| Multicam angle | `Cam A` | `Cam A` |
| Multicam clip on a timeline | `Interview Day 1` | `Interview Day 1` |

Multicam angles are listed under Multicam too, so `-kd:angle` leaves them out.

!!! guide "[Using Change Case](/in-action/using-change-case/)"
