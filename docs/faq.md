---
title: "FAQ"
icon: octicons/question-24
---
# Frequently Asked Questions

## What does ReEntry Pro do?

**ReEntry Pro** renames markers, notes, projects, clips, compound clips, multicam clips, synchronised clips, captions, and clip Info fields (Metadata) inside Final Cut Pro XML on your Mac. Open a timeline or library export, build an [operation stack](/user-guide/operations), preview New Name, then Apply, Save, or Send.

See also [Overview](/user-guide/overview) and [Main Window](/user-guide/main-window).

## How is ReEntry Pro different from renaming in Final Cut Pro?

Final Cut Pro offers two ways to rename in bulk, each for one job:

| | **ReEntry Pro** | Final Cut Pro |
|--|-----------------|---------------|
| What it renames | Markers, marker notes, projects, clips (in the browser and on every timeline), compound, multicam, and synchronised clips, captions, and Info fields | Find and Replace Title Text: the words in title clips. Apply Custom Name: clips selected in the browser |
| How names change | A stack of operations: find and replace, patterns, trimming, case, numbering, tags, and lists | Literal find and replace, or a whole new name built from a naming preset |
| Preview | Every row's new name, side by side with the current one, before anything is applied | None for Find and Replace; one sample name in the Naming Presets window |
| Reuse | Saved operations, for every kind of item | Naming presets, for clips |

**ReEntry Pro** works alongside Final Cut Pro rather than replacing these tools: it reads the XML you export, and the renamed copy goes back into Final Cut Pro.

See also [Find and Replace Problem](/case-study/find-and-replace-problem).

## How is ReEntry Pro different from renaming in CommandPost v3?

CommandPost v3's Workflow Extension includes Batch Rename. You add rename steps in order, then choose Read Browser Selection to see each selected clip's current and proposed name. That read requires CommandPost Helper. Changing a marker is not part of this panel. It is a separate Search Console action.

| | **ReEntry Pro** | CommandPost v3 |
|--|-----------------|----------------|
| What it renames | Markers, marker notes, projects, clips (in the browser and on every timeline), compound, multicam, and synchronised clips, captions, and Info fields | Batch Rename: clip names selected in the Browser |
| Markers | Marker names, notes, and types, in the same stack as every other item | A separate Search Console action, one timeline marker at a time. Marker notes are not part of that action |
| How names change | A stack of operations: find and replace, patterns, trimming, case, numbering, tags, and lists | Ordered steps: prefix, suffix, find and replace, numbering, and case |
| Search | [Search](/user-guide/search), Applies to, and Only when choose which rows a step changes, including marker type, scene, reel, and role | Batch Rename uses the Browser selection you already made |
| Metadata Tags | New names can be built from more than 30 [Metadata Tags](/user-guide/metadata-tags), such as Clip Name, Scene, Timecode, and Frame Rate | Steps use the text you type |
| Preview | Every row's new name, side by side with the current one, before anything is applied | Read Browser Selection shows the current and proposed names. Requires CommandPost Helper |
| How it applies | A fresh XML copy. The original file is left untouched | One Browser clip at a time, through CommandPost Helper and Accessibility. If the Browser changes, the batch stops, and clips already renamed stay renamed |
| What it needs | Final Cut Pro XML on your Mac | CommandPost Helper, with Accessibility access, for Batch Rename and for the marker action |
| Price | USD $18.99 | USD $79.99 |

Batch Rename and the marker action follow Final Cut Pro's on-screen controls through Accessibility. They work smoothly when the Browser, the selection, and the marker editor are in the state CommandPost expects. When a control is not ready, CommandPost stops rather than guessing, and any clips already renamed stay renamed. **ReEntry Pro** reads the XML on your Mac, so the same stack runs without depending on which panel is open.

**ReEntry Pro** does not replace CommandPost. CommandPost does many other jobs. For batch renaming, **ReEntry Pro** covers more kinds of items, in one stack, and can search those items and build names from their metadata before anything is written back to Final Cut Pro.

See also [Search](/user-guide/search), [Metadata Tags](/user-guide/metadata-tags), and [Operations](/user-guide/operations).

## Can I open a timeline and a library?

Yes. **ReEntry Pro** opens both timeline and library Final Cut Pro XML — a single project export (`.fcpxml`) or a library package (`.fcpxmld`). Drag either from Final Cut Pro, drop a file onto the window, or use `File` → `Open XML…` (++cmd+o++).

See also [Main Window › Opening a document](/user-guide/main-window/#opening-a-document).

## Can I open several files at once?

Yes. Choose several files in `File` → `Open XML…`, or drop several onto the window. Each document's rows appear in the same list, and one stack renames them all.

| Action | With several documents open |
|--------|-----------------------------|
| Apply | Renames rows in every document |
| Save | Works with one document at a time; clear the others first |
| Send to Final Cut Pro | Sends every document that has renamed items |
| Export Current Names | One spreadsheet, with a Document column |

If some files fail to open, the others stay open and an alert names each failed file.

## Which Final Cut Pro XML versions can I open?

Timeline and library exports from current and recent versions of Final Cut Pro open as they are, whether `.fcpxml` or `.fcpxmld`. Older XML opens too, with two limits that come from the format itself:

| Final Cut XML version | Open | Save as `.fcpxml` | Save as `.fcpxmld` | Metadata |
|-----------------------|------|-------------------|--------------------|----------|
| 1.10 and newer | Yes | Yes | Yes | Every Info field |
| 1.2 to 1.9 | Yes | Yes | No | Every Info field |
| Before 1.2 | Yes | Yes | No | Notes only |

## Do I need Final Cut Pro installed?

| Task | Needs Final Cut Pro? |
|------|----------------------|
| Open an `.fcpxml` or `.fcpxmld` file | No |
| Drag a timeline or library out of Final Cut Pro | Yes, to drag from it |
| Rename, Apply, Save, export reports and lists | No |
| Send to Final Cut Pro | Yes |

!!! info "Info"
    Without Final Cut Pro, Send stays unavailable. The rest of the app continues to work.

## I have two editions of Final Cut Pro. Which one does Send use?

If you have both Final Cut Pro and Final Cut Pro Creator Studio installed, **ReEntry Pro** sends to the one you are working in, so there is nothing to set.

| When you click `Send to Final Cut Pro` | Send opens |
|------|------|
| One edition is open | That edition |
| Both are open | The one you used last |
| Neither is open | Your Mac's default app for Final Cut Pro XML files |
| Neither is open, and the default app is not Final Cut Pro | Final Cut Pro, then Final Cut Pro Creator Studio, then the trial |

To choose which edition opens when neither is running, select any `.fcpxml` file in Finder, choose `File` → `Get Info`, pick the edition under `Open with`, and click `Change All`.

## Does ReEntry Pro modify the file I opened?

No. The file or library you open is never overwritten. Save and Send always write a new copy. Suggested Save names add `-ReEntry Pro` to the original stem.

## What kinds of items can be renamed?

Marker Names, Marker Notes, Projects, Clips, Compound Clips, Multicam, Synchronized Clips, Captions, and Metadata (Notes, Reel, Scene, Take, Camera Angle, Camera Name). Use the [kind filter](/user-guide/main-window/#kind-filter) (++cmd+0++ through ++cmd+9++) to show one kind at a time.

- Clips of every media type: video with audio, video only, audio only, still images, and layered graphics such as Photoshop files. See also [Main Window › Clips and media types](/user-guide/main-window/#clips-and-media-types).
- Compound and multicam clips once each: renaming one renames every use of it, in the browser and on every timeline, as in Final Cut Pro.
- The angles of multicam clips, listed under Multicam. See also [Main Window › Multicam angles](/user-guide/main-window/#multicam-angles).
- The Info fields of the clips inside multicam angles, under Metadata.

Events, titles, generators, keywords, collections, effects, transitions, gaps, and media files on disk are not renamed. See also [Why doesn't ReEntry Pro rename events, titles, or keywords?](#why-doesnt-reentry-pro-rename-events-titles-or-keywords)

## Why doesn't ReEntry Pro rename events, titles, or keywords?

**ReEntry Pro** renames the items editors name themselves and look up by name, where a batch rename is safe. Everything else is left to Final Cut Pro, for these reasons:

| Item | Why it is left alone |
|------|----------------------|
| Events | Rename events in Final Cut Pro, which updates everything that refers to them. Changing an event's name in the XML and importing it back can bring in a new event beside the old one, splitting clips and the information you expect to find together |
| Titles and generators | Their names are Final Cut Pro's own names for the effect they use; the words on screen are part of the title itself |
| Keywords and keyword collections | A keyword is stored as text on every clip that uses it. Renaming one safely means rewriting all of those clips, which Final Cut Pro does in one step |
| Smart collections and folders | They organise the browser; they are not names on the timeline |
| Effects, filters, and transitions | Their names are Final Cut Pro's names for the effect, not names you gave |
| Gaps | A gap is always called Gap |
| Media files | **ReEntry Pro** never renames or moves files on disk. See also [Does ReEntry Pro rename my media files or change my library?](#does-reentry-pro-rename-my-media-files-or-change-my-library) |

Keeping to this scope is what lets **ReEntry Pro** write a renamed copy that Final Cut Pro imports exactly as before, with only the names you chose changed.

## Does ReEntry Pro rename my media files or change my library?

No. **ReEntry Pro** only changes names inside the Final Cut Pro XML. It never renames media files on disk, never touches your Final Cut Pro library, and never modifies the XML you opened. To use the new names, import the file you saved into Final Cut Pro, or use Send to Final Cut Pro, which does the import for you.

!!! info "Info"
    A clip's name in Final Cut Pro is not the same as its media file's name. Renaming a clip here leaves `A001_C002.mov` on disk exactly as it is.

## What is the difference between a multicam angle and Camera Angle?

They are two separate things:

- A multicam angle is one camera inside a multicam clip, such as A, B, or C. Its name is listed under Multicam, and Search `kd:angle` finds it.
- Camera Angle is an Info field on a clip, listed under Metadata, and Search `an:` or `kd:camera angle` finds it.

When Final Cut Pro builds a multicam clip, it copies each angle's name into the Camera Angle of the clips inside that angle. After that, they are separate: renaming one never changes the other.

!!! info "Info"
    The clips inside each angle are Final Cut Pro's own copies of the browser clips, with Info fields of their own. To change the Camera Angle Final Cut Pro shows inside a multicam clip, search `kd:camera angle in:multicam`. Changing the browser clip's Camera Angle leaves those copies as they are.

## How are captions handled?

Caption rows show the on-screen text, one line per text block. Renames keep each line in place so layout and styling stay intact. Captions with mixed styling, or captions **ReEntry Pro** cannot safely rewrite, stay locked. Hand rename a multi-line caption with one line per block (Option-Return for a new line).

See also [Main Window › Captions](/user-guide/main-window/#captions).

## Which caption formats are supported?

ITT, SRT, and CEA-608 captions, in any language. Rename them like any other row; captions with several lines keep one line per text block, so their layout in Final Cut Pro is unchanged. Captions with mixed styling inside a line stay locked so that styling is never lost.

Search captions by language and format with `lg:` and `cf:` — for example `lg:english cf:srt`.

## What is Metadata?

Metadata lists Final Cut Pro Info fields — Notes, Reel, Scene, Take, Camera Angle, and Camera Name — so you can rename or fill them like other rows. Empty fields appear only with `st:empty` in Search.

See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Which metadata does ReEntry Pro support?

**ReEntry Pro** supports the metadata editors use most, in two ways:

| Use | Metadata |
|-----|----------|
| Renamed or filled in as rows | Notes, Reel, Scene, Take, Camera Angle, and Camera Name |
| Read into new names as [Metadata Tags](/user-guide/metadata-tags) | Everything above, plus event, project, clip, timecode, marker, role, and caption details; dates such as Import Date and Date Modified; media details such as File Name, Duration, Resolution, Frame Rate, and Audio Rate; and the camera's ISO and White Balance |

Every value is read from the Final Cut Pro XML itself. **ReEntry Pro** never opens your media files, so information that only the media file holds, such as its codec or the camera's manufacturer, is not available.

## Why can't I fill some Metadata fields?

Final Cut Pro's format decides which Info fields each item can hold, and **ReEntry Pro** only offers those:

| Item | Fields it can hold |
|------|--------------------|
| Clip, compound clip, synchronised clip | Notes, Reel, Scene, Take, Camera Angle |
| Multicam clip | Reel, Scene, Take, Camera Angle (no Notes) |
| Media file | Camera Name, listed once per media file rather than per clip |
| Any item in files older than Final Cut XML 1.2 | Notes only |

An existing value that **ReEntry Pro** cannot locate safely in the file is shown as locked (`This value could not be matched to the file`) and is never changed.

## Why are some markers missing from the list?

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, the kind counts, numbering, and renames unless Search includes `st:hidden`.

See also [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers).

## What is the operation stack?

The left sidebar holds ordered rename cards that run top to bottom. Each card sees the name the card above produced. You can turn cards off, narrow them with Applies to and Only when, and Save / Load named stacks. A stack holds between 1 and 50 cards.

Modes include Find & Replace, Regular Expression, Trim, Suffix, Prefix, Rename To, Change Case, Number Sequence, Marker Type, and From List.

See also [Operations](/user-guide/operations).

## What are Metadata Tags?

Metadata Tags let you mix Final Cut Pro metadata with ordinary text in Suffix, Prefix, Find & Replace's replacement, Number Sequence's base name, and Rename To. There are over 30, in groups: names and places (such as `Clip Name`, `Project`, and `Timecode`), Info fields (such as `Scene` and `Reel`), markers, roles, and captions, dates and times (such as `Current Date` and `Import Date`), and media (such as `Resolution` and `Frame Rate`).

If a tag has no value for a row, that card leaves the name unchanged rather than writing half a name. The current date and time are read once for the whole preview, so every row gets the same value and Apply writes exactly what the preview showed.

See also [Metadata Tags](/user-guide/metadata-tags).

## Can I rename a single row by hand?

Yes. Double-click a row, or choose `Rename…` from its context menu, and type the new name. ++return++ confirms it as one undo step; ++escape++ cancels. A caption can have several lines — press ++option+return++ for a new line.

See also [Main Window › Rename by hand](/user-guide/main-window/#rename-by-hand).

## Can I rename from a spreadsheet or a shot list?

Yes, with a [From List](/user-guide/operations/from-list) card. There are three ways in:

| Way | What you paste or import | Which rows get the names |
|-----|--------------------------|--------------------------|
| In Order | One new name per line | The rows in File or Timeline Order |
| Pairs | `Old, New` lines, or two columns copied from Numbers or Excel | Every row with that old name |
| Round trip | `File` → `Export Current Names…` (++option+shift+cmd+e++), with only the New Name column edited, then Import… on the card | The exact row each line came from, even when several rows share a name |

!!! info "Info"
    Save the spreadsheet as CSV UTF-8 or tab-separated text. See also [Troubleshooting › Import](/troubleshooting/#cannot-import-this-file) if a file will not import.

    Only captions and marker notes can have several lines. A new name with line breaks for any other row is shown as a problem and skipped. See also [Troubleshooting › Name cannot have line breaks](/troubleshooting/#name-cannot-have-line-breaks).

## Can I change a marker's type without renaming it?

Yes. A [Marker Type](/user-guide/operations/marker-type) card turns markers into Standard, To Do, Completed, or Chapter markers and leaves their names alone. Use From to choose which markers change, and Only when to narrow them further — for example `cl:A001` for one clip's markers.

## Can I keep the letter case when replacing a word?

Yes. Turn on `Match case` on a [Find & Replace](/user-guide/operations/find-replace) card: replacing `cat` with `dog` then turns `Cat` into `Dog` and `CAT` into `DOG`. Match case works while `Case sensitive` is off.

## Why didn’t Number Sequence use consecutive numbers?

Number Sequence only counts rows that card still reaches after Applies to, Only when, Search, the kind filter, and selection. Skipped kinds and non-matching Only when rows do not consume a number. A row whose Base name tag has no value (for example No Project) keeps its name but does keep its place in the count, so the numbers show a gap there — set Only when to `pj:*` (or the tag's own code) so only rows with that value are counted. Turn on `Restart for each project` only when you want each project to start again from Starting number.

See also [Number Sequence](/user-guide/operations/number-sequence) and [Troubleshooting](/troubleshooting/#number-sequence-skipped-numbers-or-restarted-oddly).

## Does ReEntry Pro warn me about duplicate names?

Yes, for the names Final Cut Pro users most often look up by name: projects in the same event, compound or multicam clips in the same document, and angles of the same multicam clip. When the preview would create a duplicate, the row being renamed shows Final Cut's duplicate stripes and `Same name as N others`. Duplicates already in the file, and markers or clips sharing a name, are not marked. It is a warning only — Final Cut Pro allows duplicates. Search `st:duplicate` lists them. See [Main Window › Duplicate names](/user-guide/main-window/#duplicate-names) for the rules and an example.

## How does Search work?

The search field narrows which rows you see — and therefore which rows the stack can rename. Type free words, or short codes such as `nm:`, `kd:`, `sc:`, and `st:`. Use `|` for OR and `sc:*` for “has any value”. Press the `i` button in the field for a compact cheat sheet inside the app.

See also [Search](/user-guide/search).

## What does Applies to do?

Every card except Marker Type has Applies to. By default it is All Items. Tick kinds (Marker Names, Clips, Captions, Metadata, and so on) to limit that card without hiding rows from the list. It only narrows — it never reaches a row Search, the kind filter, or the selection has already left out. Number Sequence and From List (In Order) count only the rows they apply to.

Marker Type always targets marker name rows and has no Applies to field — use Only when or Search instead.

See also [Operations › Applies to](/user-guide/operations/#applies-to).

## What is the difference between Search and Only when?

They use the same short-code syntax, but they work at different levels.

| | Search field | Only when |
|--|--------------|-----------|
| Where | Above the list | On each card |
| What you see | Only the rows it finds; the rest are hidden | Every row; nothing is hidden |
| Which cards it affects | Every card: only visible rows are renamed | That one card; the others still run on every selected row |
| Apply | Renames only the visible, selected rows | Renames every selected row, each card on the rows its Only when finds |
| Saved with the operation | No: it is your current view | Yes: saved and loaded with the card |
| Number Sequence | Counts the visible rows | That card counts only the rows its Only when finds |
| Hidden markers and empty fields | Lists them with `st:hidden` or `st:empty` | Reaches them only when Search lists them |
| Tests a row's | Current Name or New Name | Current Name, before any card runs |

With a single card, Search `mk:chapter` and Only when `mk:chapter` rename the same rows — the difference is only whether other rows stay on screen. With several cards, Only when can give each step its own filter in one Apply (for example Prefix `CH – ` only when `mk:chapter`, and Prefix `TODO – ` only when `mk:todo`), which Search alone cannot do.

Rule of thumb: Search means “I only want to work on these rows right now.” Only when means “this step of the recipe applies only to these rows every time the operation is loaded.”

See also [Operations › Only when](/user-guide/operations/#only-when).

## Which short codes work in Only when?

The same codes as [Search](/user-guide/search): `nm:`, `cn:`, `nn:`, `ev:`, `pj:`, `cl:`, `in:`, `nt:`, `re:`, `sc:`, `tk:`, `an:`, `cm:`, `kd:`, `mk:`, `rl:`, `lg:`, `cf:`, `st:`, and free text, with `|` for OR, `*` for “has any value”, and `-` to exclude.

Only when is tested on each row before the stack runs, so it never sees New Name changes from cards above: `nm:`, `cn:`, and `nn:` all read the Current Name there. For the same reason, `st:` in Only when knows only `applied`, `hidden`, and `empty`, not the preview's statuses such as `changed`. Use Search when you want to hide rows from every card at once.

Useful Only when recipes:

| Goal | Only when |
|------|-----------|
| Chapter markers only | `mk:chapter` |
| To Dos in one project | `mk:todo pj:Scene 13` |
| Clips that have a Scene | `kd:clip sc:*` |
| Clips missing a Scene | `kd:clip -sc:*` |
| Markers on one roll | `cl:A001_C002 kd:marker` |
| Dialogue captions | `rl:dialogue kd:caption` |
| Empty Reel Metadata | `kd:reel st:empty` |
| Exclude chapters | `kd:marker -mk:chapter` |
| Audio-only clips | `kd:audio` |
| Multicam angles | `kd:angle` |
| Camera Angle inside multicam clips | `kd:camera angle in:multicam` |

## Can I use Search, Applies to, and Only when together?

Yes. A common pattern is Search `cl:A001_C002` (or `pj:Scene 13`) to narrow the workspace, Applies to `Marker Names` on a card, and Only when `mk:todo` so that card only changes To Do markers inside the search. Other cards in the stack can use different Only when values in the same Apply.

See also [Search](/user-guide/search) and the examples under each [operation](/user-guide/operations).

## What is the difference between Apply, Save, and Send?

| | Apply | Save | Send to Final Cut Pro |
|--|-------|------|-----------------------|
| Shortcut | ++cmd+s++ | ++shift+cmd+s++ | ++option+cmd+s++ |
| What it does | Commits the New Name preview (and any Marker Type changes) in the open document | Writes a new `.fcpxml` or `.fcpxmld` | Writes a renamed copy and opens it in Final Cut Pro |
| Writes a file | No | Yes | Yes, into the app's cache |
| Documents | Every open document | One open document at a time | Every document that has renamed items |
| Undo | `Edit` → `Undo Rename`, up to 100 steps | Not needed: the opened file is never changed | Not needed for the opened file. Choosing Replace in Final Cut Pro changes your library, so back it up first |

Save and Send include the New Name preview, so you do not need to press `Apply` first.

See also [Main Window › Apply, Save, and Send](/user-guide/main-window/#apply-save-and-send).

## When should I use Send to Final Cut Pro as New Copy?

Use it when you changed markers to To Do, or changed Info fields such as Scene or Take, and those changes do not come back into the library they came from. It arrives as a new event beside the original, with the date and time added to the event's name. The projects in the event keep the names you gave them.

See also [Troubleshooting › Changes do not come back into Final Cut Pro](/troubleshooting/#changes-do-not-come-back-into-final-cut-pro).

## Will Final Cut Pro accept the renamed file?

Yes. **ReEntry Pro** does not rebuild the XML. It writes a copy of the original file with only the renamed values changed — every other character, from metadata to effects and retiming, stays exactly as Final Cut Pro wrote it. When a Metadata value is added where there was none, it goes where Final Cut Pro's own format expects it.

If **ReEntry Pro** cannot match a value safely to the original text, it refuses to save rather than risk a damaged file. See also [Troubleshooting](/troubleshooting/#the-final-cut-xml-structure-could-not-be-matched).

## Final Cut Pro shows FCPXML warnings when I import the renamed file. Why?

Most likely the warnings come from the original timeline or library, not from the renaming. **ReEntry Pro** changes only the names you chose and leaves every other character as Final Cut Pro wrote it.

To check, export an FCPXML from the original library in Final Cut Pro and import that file back, without opening it in **ReEntry Pro**. If the same warnings appear, they come from the original library or timeline. If the original imports cleanly but the renamed file does not, please contact support and include both files.

See also [Troubleshooting › FCPXML warnings](/troubleshooting/#final-cut-pro-shows-fcpxml-warnings-on-import).

## How do I keep a record of what I renamed?

Choose `File` → `Export Rename Report…` (++shift+cmd+e++) after Apply. The CSV lists every applied change since the file was opened — document, project, kind, original and new name, original and new marker type, and timecode. It opens in Numbers or Excel.

Exported file names include the document, -ReEntry Pro, and the date and time, such as `Edit Rename Report-ReEntry Pro 2026-12-08-1430.csv`, so earlier exports are never replaced.

## Where are my saved operations stored, and can I move them to another Mac?

Saved operations live in a file called `operations.json` in **ReEntry Pro**'s support folder. Use Open Preference Folder (from the sidebar's Load menu, or `Settings` → `Operations`) to find it. To move your stacks, quit **ReEntry Pro**, copy `operations.json` into the same folder on the other Mac, and open **ReEntry Pro** again.

A saved operation keeps every card exactly as it was, including Applies to, Only when, Match case, and any From List list. A list exported with Export Current Names only matches the file it came from; Pairs and In Order lists work on any file.

## Will my saved operations still work after an update?

Yes. Operations saved in an earlier version of **ReEntry Pro** open in later versions exactly as they were saved, including when an update adds new operations, options, or Metadata Tags. Each release is tested to make sure every saved operation from an earlier version still loads.

An operation saved in a newer version may use an operation or tag that an older version does not have. Keep **ReEntry Pro** up to date to open it in full.

## How large a file can ReEntry Pro handle?

Large timelines and libraries with many thousands of rows are fine. On an Apple silicon Mac, a library export of almost 30 MB opens in a couple of seconds, and searching or editing a card updates the preview in a fraction of a second.

## Does ReEntry Pro work offline? Is my data private?

Yes. Renaming runs entirely on your Mac. **ReEntry Pro** does not connect to any server operated by Us, and it does not collect, store, transmit, or track personal or usage data.

See also [Privacy Policy](/privacy).

## Can support for more metadata or a new feature be added?

It may be. Suggestions are welcome, and each one is reviewed on its own merits: how it would be used, how many users it would help, and whether it can be added without affecting the reliability of the files **ReEntry Pro** writes. Metadata is added only where Final Cut Pro stores it in its XML, so that every value can be read and written back exactly.

There is no guarantee that a suggestion will be added, or a set timeframe for one that is. To make a suggestion, contact us [here](https://tech.theacharya.co), with a short description of your workflow and an example of the names you would like to produce.

## Is there a trial version of ReEntry Pro?

There is currently no dedicated trial version of **ReEntry Pro**. You can open, rename, Apply, and Save without Final Cut Pro installed; only Send needs Final Cut Pro.

## I do not wish to purchase ReEntry Pro.

That is entirely understandable. You can always rename items directly in Final Cut Pro without **ReEntry Pro**.

## I have purchased ReEntry Pro and am not satisfied with it. Can I request a refund?

Apple provides a mechanism for requesting refunds on App Store purchases. Please refer to the steps outlined on Apple's official support [pages](https://support.apple.com/en-us/118223) to submit your request.

## Does ReEntry Pro support Intel-based Macs?

No. **ReEntry Pro** is built and optimised exclusively for Apple silicon.

## Why is ReEntry Pro only available on the latest macOS versions?

**ReEntry Pro** requires macOS 26.0 or later, owing to Apple's policy of restricting new software features and frameworks to their most recent operating system releases. Whilst these features may technically function on older systems, Apple provides no official support for such compatibility, which presents considerable challenges for developers who must then choose between implementing extensive workarounds or confining support to older OS versions.

As an independent developer, we have elected to support the current major release of macOS, so as to avoid the complexities and time-consuming nature of such workarounds. This is a matter of practicality and efficiency, and is in no way a reflection of any lack of effort or dedication on our part.

## Were AI and LLMs used in the development of ReEntry Pro?

Yes, though the extent varied across different parts of the application. Reading Final Cut Pro XML relies on [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), which was developed with substantial assistance from various large language models. The rest of the application was also developed with AI and LLM tools used alongside conventional review and testing.

In short, AI played a meaningful role throughout the development process. All changes are reviewed and tested before release.
