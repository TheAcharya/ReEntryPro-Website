---
title: "Find and Replace Problem"
icon: octicons/file-24
---
# Find and Replace Problem

![](/assets/fcp_find_replace.png)
/// caption
Final Cut Pro's Find and Replace Title Text
///

## Names Are Everywhere in an Edit

A Final Cut Pro library is full of names. Every marker, marker note, clip, compound clip, multicam clip, synchronised clip, caption, and project carries one, and so do the Info fields editors rely on: Reel, Scene, Take, Camera Angle, Camera Name, and Notes.

Those names travel well beyond the timeline. They become the markers a colourist works through, the notes a sound editor reads, the shot names in a VFX turnover, the chapters in a delivery, and the captions an audience sees. When a naming convention changes, a show is re-versioned, or a client renames a character, every one of those names may need to change with it.

## Final Cut Pro's Find and Replace

Final Cut Pro does have a Find and Replace window, `Edit` → `Find and Replace Title Text`. It finds a word or phrase and replaces it, with options to match case, match whole words, and loop the search, and buttons to replace one instance, replace and move to the next, or replace them all.

As its name says, it works on title text. It can look in the selected title or, as the Final Cut Pro User Guide puts it:

!!! quote

    *"Search for text across all the title clips in your project"*

    **[Apple](https://support.apple.com/guide/final-cut-pro/welcome/mac)** — *Final Cut Pro User Guide for Mac*

That is the whole of its reach: the words on screen in title clips, within one project.

## Everything It Does Not Reach

Marker names, marker notes, clip names, compound and multicam clips, synchronised clips, captions, project names, and Info fields all sit outside the Find and Replace window. Renaming them in Final Cut Pro means working through them one at a time, or rebuilding them by hand:

- A marker is renamed by opening it, typing the new name, and moving on to the next.
- A caption is edited one caption at a time, with care to keep each line in place.
- An Info field such as Scene or Take is typed into the Info inspector. Several selected clips can share one value, but each clip cannot get its own value, such as a number in sequence.
- A naming change across several projects means opening each project and repeating the same work.

Final Cut Pro does offer a batch rename for clips: in the Info inspector, `Apply Custom Name` renames the clips selected in the browser using a naming preset built from metadata tokens such as Clip Info, Date/Time, Format, and Camera. A preset can number clips with a counter and keep the current name as one of its tokens. It is designed for tidying camera names after import.

![](/assets/fcp_naming_presets.png)
/// caption
Final Cut Pro's Naming Presets
///

It works only on clips in the browser, not on their copies in a timeline, markers, captions, projects, or Info fields. And it always builds a whole new name from its tokens: it cannot change part of an existing name, show each clip's new name before it is applied, or take names from a list.

On a feature with hundreds of markers, a series with thousands of captions, or a multicam shoot with dozens of angles, that is hours of careful, repetitive typing, and every keystroke is a chance for a typo that nobody notices until delivery.

## No Patterns, No Preview, No Recipe

Even where Find and Replace does reach, it works on literal text alone. There is no way to:

- Match a pattern, such as any take number, any version suffix, or a number that should move to the front.
- Build a name from other information, such as the clip's reel, the project, or where the item sits on the timeline.
- Number a set of items in the order they play.
- Change letter case, trim a name, or rename from a list prepared in a spreadsheet.
- See every change side by side before committing to it.
- Save the steps and run the same clean-up on the next episode.

Each of these is routine in other parts of post-production, where batch renaming tools have long been standard for files on disk. Inside the edit, where the names matter most, they are missing.

## The Missing Piece

Final Cut Pro is very good at keeping names attached to the right media, and at carrying them out to every department. What it lacks is a way to change many names at once: to find them wherever they sit in a timeline or library, rewrite them with patterns and metadata, preview the result, and bring the renamed work back into Final Cut Pro safely.

**Is it conceivable to craft an application that renames markers, clips, captions, and metadata across a whole Final Cut Pro timeline or library in one pass, with every change previewed before it is applied?**
