---
title: "Find and Replace Problem"
icon: octicons/file-24
---
# Find and Replace Problem

![Final Cut Pro's Find and Replace Title Text](/assets/fcp_find_replace.png)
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

    **[Apple](https://support.apple.com/guide/final-cut-pro/find-and-replace-text-verc5d34470/mac)** — *Final Cut Pro User Guide for Mac*

That is the whole of its reach: the words on screen in title clips, within one project.

## Everything It Does Not Reach

Marker names, marker notes, clip names, compound and multicam clips, synchronised clips, captions, project names, and Info fields all sit outside the Find and Replace window. Renaming them in Final Cut Pro means working through them one at a time:

- A marker is renamed by opening it, typing the new name, and moving on to the next.
- A caption is edited one caption at a time, with care to keep each line in place.
- An Info field such as Scene or Take is typed into the Info inspector. Several selected clips can share one value, but each clip cannot get its own value, such as a number in sequence.
- A naming change across several projects means opening each project and repeating the same work.

On a feature with hundreds of markers, a series with thousands of captions, or a multicam shoot with dozens of angles, that is hours of careful, repetitive typing, and every keystroke is a chance for a typo that nobody notices until delivery.

## Apply Custom Name

Final Cut Pro does have one batch rename, and it is for clips. The [Final Cut Pro User Guide](https://support.apple.com/guide/final-cut-pro/ver16e105/mac) presents it as a way to replace the names a camera gives clips, once the media is imported: select the clips in the browser, open the Info inspector, and choose a naming preset from the `Apply Custom Name` pop-up menu.

![Final Cut Pro's Naming Presets](/assets/fcp_naming_presets.png)
/// caption
Final Cut Pro's Naming Presets
///

A naming preset is built in the Naming Presets window by dragging tokens from four groups, Clip Info, Date/Time, Format, and Camera, into a Format field, with characters such as spaces or underscores typed between them. Final Cut Pro comes with four presets: `Clip Date/Time`, `Custom Name with Counter`, `Original Name from Camera`, and `Scene/Shot/Take/Angle`. A preset can include the clip's `Current Name`, a `Counter` that starts at a chosen number with a chosen number of digits, and one line of `Custom Name` text.

For tidying a fresh import, that works well. For anything else it is basic, and the way it works is not always obvious:

- Browser clips only. The User Guide describes it for clips selected in the browser, and only those are renamed: a clip already edited into a project keeps its old name on the timeline. Markers, marker notes, captions, projects, and Info fields are not renamed by it either.
- It builds a name; it does not edit one. Text can go before or after the `Current Name` token, but nothing can find a word inside a name and replace it, remove part of a name, trim it, change its case, or match a pattern.
- One name for all, or a preset. With several clips selected, typing in the Info inspector's Name field gives every one of them that same name. Anything that differs from clip to clip, even a number, needs a naming preset, and the preset holds its `Custom Name` text and the counter's starting number, so a different word or starting number means opening the Naming Presets window and editing the preset before renaming.
- One sample, not every clip. The window shows a single example under the Format field. It does not list each selected clip with the name it is about to get, so the result is seen only after the names are changed.
- A simple counter. The counter has a starting number and a number of digits. It cannot count in steps, start again for each project, or follow the order the clips play in a timeline.
- Info fields are read, never written. `Reel`, `Scene`, `Shot/Take`, and `Angle` can go into a name, but a preset cannot write a value into those fields.
- No lists. Names prepared in a spreadsheet, such as a client's shot list, cannot be applied.

## No Patterns, No Preview, No Steps

Between them, Find and Replace Title Text and Apply Custom Name still leave no way to:

- Match a pattern, such as any take number, any version suffix, or a number that should move to the front.
- Build a marker, caption, or project name from other information, such as its clip's reel or scene, or where it sits on the timeline.
- Number markers, captions, or clips in the order they play.
- Change letter case, trim a name, or rename from a list prepared in a spreadsheet.
- See every change side by side before committing to it.
- Save a clean-up made of several steps, such as a replace, a case change, and a renumber, and run it again on the next episode.

Each of these is routine in other parts of post-production, where batch renaming tools have long been standard for files on disk. Inside the edit, where the names matter most, they are missing.

## The Missing Piece

Final Cut Pro is very good at keeping names attached to the right media, and at carrying them out to every department. What it lacks is a way to change many names at once: to find them wherever they sit in a timeline or library, rewrite them with patterns and metadata, preview the result, and bring the renamed work back into Final Cut Pro safely.

**Is it conceivable to craft an application that renames markers, clips, captions, and metadata across a whole Final Cut Pro timeline or library in one pass, with every change previewed before it is applied?**
