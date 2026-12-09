---
title: "Change Case"
icon: octicons/typography-24
---
# Change Case

![Change Case](/assets/rp-operations-07.png)
/// caption
Change Case
///

Change the letter case of the whole name.

!!! info "Info"
    Change Case rewrites the **entire** Current Name (each caption line separately for camelCase/snake_case). For one word inside a longer name, use [Find & Replace](/user-guide/operations/find-replace) or [Regular Expression](/user-guide/operations/regular-expression).

!!! guide "[Using Change Case](/in-action/using-change-case.md/)"

<hr>

## Case Type


![Case Type](/assets/rp-operations-07-1.png)
/// caption
Case Type
///

| Option | Result |
|--------|--------|
| [UPPERCASE](#uppercase) | Every letter upper case |
| [lowercase](#lowercase) | Every letter lower case <span class="md-badge">Default</span> |
| [Title Case](#title-case) | Capitalises the first letter of each word; leaves the rest of each word as it is |
| [camelCase](#camelcase) | Words joined with an upper-case letter at each boundary; no spaces |
| [snake_case](#snake_case) | Words joined with underscores; letters lower case |

camelCase and snake_case run **per line** on multi-line captions and notes so each line is joined on its own.

### UPPERCASE

Suppose the Current Name is `wide shot v2`. Choose **UPPERCASE**. The New Name becomes `WIDE SHOT V2`.

Accented letters follow the same rules: `Café` becomes `CAFÉ`.

!!! info "Info"
    Digits and punctuation stay as they are — only letters change case. A full stop in the name is part of the title, not a file extension separator.

### lowercase

Suppose the Current Name is `Wide Shot V2`. Choose **lowercase**. The New Name becomes `wide shot v2`. Accented letters follow the same rules: `CAFÉ` becomes `café`.

!!! info "Info"
    **lowercase** is the <span class="md-badge">Default</span> Case Type. Put it above **Title Case** when you need a conventional title shape from an all-caps name — see [Title Case after lowercase](#title-case-after-lowercase).

### Title Case

Suppose the Current Name is `wide shot v2`. Choose **Title Case**. The New Name becomes `Wide Shot V2`.

Mid-word capitals are kept as they are. A Current Name of `WIDE SHOT` stays `WIDE SHOT`; `BBC interview` becomes `BBC Interview`; `iPhone clip` becomes `IPhone Clip`. Camera-style names such as `A001_C002` are left alone. A hyphen starts a new word (`b-roll` → `B-Roll`), but an apostrophe does not (`don't stop` → `Don't Stop`). Digits do not open a word (`take 01a` → `Take 01a`). Spacing is kept, so `  two  spaces ` becomes `  Two  Spaces `.

!!! info "Info"
    Roll codes like `A001_C002` are treated as a single token — Title Case will not split them into `A001_ C002`. For forced lower roll codes, use **lowercase** instead.

#### Title Case after lowercase

Title Case keeps mid-word capitals, so all-caps words stay loud. To force a conventional title shape, put a **lowercase** card above **Title Case** in the stack. Suppose the Current Name is `BBC INTERVIEW`. After lowercase it is `bbc interview`; after Title Case it becomes `Bbc Interview`.

!!! info "Info"
    Stack order: cards above run first. Put Change Case **below** [Trim](/user-guide/operations/trim) or [Prefix](/user-guide/operations/prefix) when separators and stems should be fixed before casing.

### camelCase

Suppose the Current Name is `wide shot v2`. Choose **camelCase**. Spaces are removed and each new word is capitalised, so the New Name is `wideShotV2`.

Hyphens, underscores, and full stops also split words: `hello-world_name.v2` becomes `helloWorldNameV2`. A single word is lower-cased only, so `Hello` becomes `hello`.

!!! info "Info"
    camelCase joins words per caption **line** — a two-line caption becomes two camelCase lines, not one merged string.

### snake_case

Suppose the Current Name is `wide shot v2`. Choose **snake_case**. The New Name becomes `wide_shot_v2`.

Mixed separators are normalised the same way: `Hello-World.Name` becomes `hello_world_name`. A bump from lower to upper case inserts an underscore, so `myClip` becomes `my_clip`. Leading and trailing underscores are trimmed, so `__Hello__` becomes `hello`.

!!! info "Info"
    snake_case can rewrite existing camelCase (`myClip` → `my_clip`) — run **lowercase** first if you need predictable word boundaries on messy source names.

## Applies to and Only when

Change Case obeys the same **Applies to** and **Only when** rules as other name cards. Examples below use different Case Types and Search short codes.

### Applies to: marker names only

Suppose markers are named `Fix COLOUR` and a clip is named `Fix COLOUR`. Tick **Marker Names** under **Applies to**, choose **snake_case**, and leave **Only when** empty. Marker New Names become `fix_colour`; the clip name stays `Fix COLOUR` because the card does not apply to clips.

!!! info "Info"
    [Applies to](/user-guide/operations/#applies-to) chooses row **kind** — same visible name on a clip and marker can diverge when only one kind is ticked.

### Only when: scene 13A clips and markers

Suppose rows in scene `13A` include `Wide SHOT` and rows elsewhere include `Wide SHOT`. Set **Only when** to `sc:13A`, choose **Title Case**, and leave **Applies to** on All Items. Matching rows become `Wide Shot`; the same text on rows without Scene `13A` is unchanged.

!!! info "Info"
    [Only when](/user-guide/operations/#only-when) `sc:13A` filters by Scene metadata, not by the letters `13A` inside the name — use `nm:` or `cn:` when the scene text only lives in Current Name.

### Only when: English captions

Set **Only when** to `lg:english kd:caption`, tick **Captions** under **Applies to**, and choose **UPPERCASE**. English caption New Names go all caps; other languages and marker or clip rows pass through this card.

!!! info "Info"
    `lg:english` plus **Applies to** **Captions** avoids uppercasing marker or clip rows in the same selection. Locked captions that cannot be renamed are skipped like other cards.

### Applies to clips with Only when: has any scene

Tick **Clips** under **Applies to**, set **Only when** to `sc:*`, and choose **lowercase**. Clips that have a Scene value are lower-cased; clips with an empty Scene (`-sc:*`) and all non-clip kinds keep their Current Names.

!!! info "Info"
    `sc:*` means any non-empty Scene; `-sc:*` on another card targets clips missing Scene — mirror the [Prefix](/user-guide/operations/prefix) empty-scene example for two-pass workflows.

### Only when: hidden markers

Put `st:hidden` in Search so hidden markers appear in the list, select them, set **Only when** to `st:hidden kd:marker`, leave **Applies to** on All Items (or tick **Marker Names**), and choose **UPPERCASE**. Only those hidden marker names go all caps; ordinary visible markers keep their Current Names even if they are also selected.

!!! info "Info"
    Hidden rows need `st:hidden` in [Search](/user-guide/search) **and** matching **Only when** — Search alone does not change which rows a saved operation touches.

### Only when: multicam in the browser

Tick **Multicam** under **Applies to**, set **Only when** to `kd:multicam in:browser`, and choose **snake_case**. Browser multicam clip names convert; timeline multicam instances and other kinds pass through this card.

!!! info "Info"
    `in:browser` limits casing to browser multicam sources — timeline angles with the same label keep their Current Names unless you widen **Only when**.

!!! guide "[Operations](/user-guide/operations)"
