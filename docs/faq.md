---
title: "FAQ"
icon: octicons/question-24
---
# Frequently Asked Questions

## What does ReEntry Pro do?

**ReEntry Pro** renames markers, notes, projects, clips, compound clips, multicam clips, synchronised clips, captions, and clip Info fields (Metadata) inside Final Cut Pro XML on your Mac. Open a timeline or library export, build an [operation stack](/user-guide/operations), preview New Name, then Apply, Save, or Send.

See also [Overview](/user-guide/overview) and [Main Window](/user-guide/main-window).

## Can I open a timeline and a library?

Yes. **ReEntry Pro** opens both timeline and library Final Cut Pro XML — a single project export (`.fcpxml`) or a library package (`.fcpxmld`). Drag either from Final Cut Pro, drop a file onto the window, or use File › Open XML… (++cmd+o++).

See also [Opening a document](/user-guide/main-window/#opening-a-document).

## Does ReEntry Pro modify the file I opened?

No. The file or library you open is never overwritten. **Save** and **Send** always write a new copy. Suggested Save names add `-ReEntry Pro` to the original stem.

## What is the difference between Apply, Save, and Send?

- **Apply** (++cmd+s++) commits the New Name preview (and any Marker Type changes) in the open document. Nothing is written to disk yet. You can Undo / Redo those batches from the Edit menu.
- **Save** (++shift+cmd+s++) writes a new `.fcpxml` or `.fcpxmld`. Save works with one open document at a time.
- **Send to Final Cut Pro** (++option+cmd+s++) writes a renamed copy and opens it in Final Cut Pro. Only documents that actually have renamed items are sent.

See also [Apply, Save, and Send](/user-guide/main-window/#apply-save-and-send).

## Do I need Final Cut Pro installed?

No for opening, renaming, Apply, and Save. Yes for **Send to Final Cut Pro**.

!!! info "Info"
    Without Final Cut Pro, Send stays unavailable. The rest of the app continues to work.

## What kinds of items can be renamed?

Marker Names, Marker Notes, Projects, Clips, Compound Clips, Multicam, Synchronized Clips, Captions, and Metadata (Notes, Reel, Scene, Take, Camera Angle, Camera Name). Use the [kind filter](/user-guide/main-window/#kind-filter) (++cmd+0++ through ++cmd+9++) to show one kind at a time.

Event names, keywords, titles, gaps, multicam angles, and media file (asset) names are left alone. A media file's Camera Name can still be filled in through Metadata.

## What is the operation stack?

The left sidebar holds ordered rename cards that run **top to bottom**. Each card sees the name the card above produced. You can turn cards off, narrow them with Applies to and Only when, and Save / Load named stacks.

Modes include Find & Replace, Regular Expression, Trim, Prefix, Suffix, Rename To, Change Case, Number Sequence, Marker Type, and From List.

See also [Operations](/user-guide/operations).

## What are Metadata Tags?

Metadata Tags such as `Name`, `Clip Name`, `Project`, and Info tags such as `Scene` or `Reel` let you mix Final Cut metadata with ordinary text in Prefix, Suffix, Find & Replace's replacement, Number Sequence's base name, and Rename To.

If a tag has no value for a row, that card leaves the name unchanged rather than writing half a name.

See also [Metadata Tags](/user-guide/metadata-tags).

## How does Search work?

The search field narrows which rows you see — and therefore which rows the stack can rename. Type free words, or short codes such as `nm:`, `kd:`, `sc:`, and `st:`. Use `|` for OR and `sc:*` for “has any value”. Press the `i` button in the field for a compact cheat sheet inside the app.

See also [Search](/user-guide/search).

## What is the difference between Search and Only when?

They use the same short-code syntax, but they work at different levels.

- **Search** decides which rows the **whole stack** can touch right now. Matching rows stay visible; everything else is hidden. Search is not saved with an operation.
- **Only when** decides which of those rows **one card** touches. The list still shows every row. The condition is saved and loaded with the card.

With a single card, Search `mk:chapter` and Only when `mk:chapter` rename the same rows — the difference is only whether other rows stay on screen. With several cards, Only when can give each step its own filter in one Apply (for example Prefix `CH – ` only when `mk:chapter`, and Prefix `TODO – ` only when `mk:todo`), which Search alone cannot do.

**Rule of thumb:** Search means “I only want to work on these rows right now.” Only when means “this step of the recipe applies only to these rows every time the operation is loaded.”

See also [Operations › Only when](/user-guide/operations/#only-when).

## What does Applies to do?

Every card except Marker Type has **Applies to**. By default it is **All Items**. Tick kinds (Marker Names, Clips, Captions, Metadata, and so on) to limit that card without hiding rows from the list. It only narrows — it never reaches a row Search, the kind filter, or the selection has already left out. Number Sequence and From List (In Order) count only the rows they apply to.

Marker Type always targets marker name rows and has no Applies to field — use Only when or Search instead.

See also [Operations › Applies to](/user-guide/operations/#applies-to).

## Can I use Search, Applies to, and Only when together?

Yes. A common pattern is Search `cl:A001_C002` (or `pj:Scene 13`) to narrow the workspace, Applies to Marker Names on a card, and Only when `mk:todo` so that card only changes To Do markers inside the search. Other cards in the stack can use different Only when values in the same Apply.

See also [Search](/user-guide/search) and the examples under each [operation](/user-guide/operations).

## Which short codes work in Only when?

The same codes as [Search](/user-guide/search): `nm:`, `cn:`, `nn:`, `ev:`, `pj:`, `cl:`, `in:`, `nt:`, `re:`, `sc:`, `tk:`, `an:`, `cm:`, `kd:`, `mk:`, `rl:`, `lg:`, `cf:`, `st:`, and free text, with `|` for OR, `*` for “has any value”, and `-` to exclude.

Only when is tested on each row **before** the stack runs, so it never sees New Name changes from cards above: `nm:`, `cn:`, and `nn:` all read the Current Name there. For the same reason, `st:` in Only when knows only `applied`, `hidden`, and `empty`, not the preview's statuses such as `changed`. Use Search when you want to hide rows from every card at once.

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

## Why didn’t Number Sequence use consecutive numbers?

Number Sequence only counts rows that card still reaches after Applies to, Only when, Search, the kind filter, and selection. Skipped kinds and non-matching Only when rows do not consume a number. A row whose **Base name** tag has no value (for example **No Project**) keeps its name but **does** keep its place in the count, so the numbers show a gap there — set Only when to `pj:*` (or the tag's own code) so only rows with that value are counted. Turn on **Restart for each project** only when you want each project to start again from **Starting number**.

See also [Number Sequence](/user-guide/operations/number-sequence) and [Troubleshooting](/troubleshooting/#number-sequence-skipped-numbers-or-restarted-oddly).

## How are captions handled?

Caption rows show the on-screen text, one line per text block. Renames keep each line in place so layout and styling stay intact. Captions with mixed styling, or captions **ReEntry Pro** cannot safely rewrite, stay locked. Hand rename a multi-line caption with one line per block (Option-Return for a new line).

See also [Captions](/user-guide/main-window/#captions).

## What is Metadata (⌘9)?

**Metadata** lists Final Cut Pro Info fields — Notes, Reel, Scene, Take, Camera Angle, and Camera Name — so you can rename or fill them like other rows. Empty fields appear only with `st:empty` in Search.

See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Why are some markers missing from the list?

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, the kind counts, numbering, and renames unless Search includes `st:hidden`.

See also [Hidden markers](/user-guide/main-window/#hidden-markers).

## Does ReEntry Pro rename my media files or change my library?

No. **ReEntry Pro** only changes names **inside the Final Cut Pro XML**. It never renames media files on disk, never touches your Final Cut Pro library, and never modifies the XML you opened. To use the new names, import the file you saved into Final Cut Pro, or use **Send to Final Cut Pro**, which does the import for you.

!!! info "Info"
    A clip's name in Final Cut Pro is not the same as its media file's name. Renaming a clip here leaves `A001_C002.mov` on disk exactly as it is.

## Will Final Cut Pro accept the renamed file?

Yes. **ReEntry Pro** does not rebuild the XML. It writes a copy of the original file with only the renamed values changed — every other character, from metadata to effects and retiming, stays exactly as Final Cut Pro wrote it. When a Metadata value is added where there was none, it goes where Final Cut Pro's own format expects it.

If **ReEntry Pro** cannot match a value safely to the original text, it refuses to save rather than risk a damaged file. See [Troubleshooting](/troubleshooting/#the-final-cut-xml-structure-could-not-be-matched).

## Which Final Cut Pro XML versions can I open?

Timeline and library exports from current and recent versions of Final Cut Pro open as they are, whether `.fcpxml` or `.fcpxmld`. Older XML opens too, with two limits that come from the format itself:

- Saving as an `.fcpxmld` bundle needs Final Cut XML **1.10** or newer. Save older files as `.fcpxml`.
- Before Final Cut XML **1.2**, clips cannot hold Info fields, so Metadata lists only **Notes** for those files.

## Can I open several files at once?

Yes. Choose several files in File › Open XML…, or drop several onto the window. Each document's rows appear in the same list, and one stack renames them all.

- **Save** works with one document at a time, so clear the others first.
- **Send to Final Cut Pro** sends every document that has renamed items.
- **Export Current Names** includes a **Document** column, so one spreadsheet can cover several files.

If some files fail to open, the others stay open and an alert names each failed file.

## Can I rename a single row by hand?

Yes. Double-click a row, or choose **Rename…** from its context menu, and type the new name. ++return++ confirms it as one undo step; ++escape++ cancels. A caption can have several lines — press ++option+return++ for a new line.

See also [Rename by hand](/user-guide/main-window/#rename-by-hand).

## Can I rename from a spreadsheet or a shot list?

Yes, with a [From List](/user-guide/operations/from-list) card. There are three ways in:

- **In order** — paste one new name per line; the rows take them in file or timeline order.
- **Pairs** — paste `Old, New` lines (or two columns copied from Numbers or Excel); every row with that old name gets the new one.
- **Round trip** — choose File › Export Current Names… (++option+shift+cmd+e++), edit only the **New Name** column in Numbers or Excel, then press **Import…** on a From List card. Each line goes back to the exact row it came from, even when several rows share a name.

!!! info "Info"
    Save the spreadsheet as **CSV UTF-8** or tab-separated text. See [Troubleshooting › Import](/troubleshooting/#cannot-import-this-file) if a file will not import.

## How do I keep a record of what I renamed?

Choose File › Export Rename Report… (++shift+cmd+e++) after Apply. The CSV lists every applied change since the file was opened — document, project, kind, original and new name, original and new marker type, and timecode. It opens in Numbers or Excel.

Exported file names include the document, **-ReEntry Pro**, and the date and time, such as `Edit Rename Report-ReEntry Pro 2026-12-08-1430.csv`, so earlier exports are never replaced.

## Can I change a marker's type without renaming it?

Yes. A [Marker Type](/user-guide/operations/marker-type) card turns markers into Standard, To Do, Completed, or Chapter markers and leaves their names alone. Use **From** to choose which markers change, and **Only when** to narrow them further — for example `cl:A001` for one clip's markers.

## Can I keep the letter case when replacing a word?

Yes. Turn on **Match case** on a [Find & Replace](/user-guide/operations/find-replace) card: replacing `cat` with `dog` then turns `Cat` into `Dog` and `CAT` into `DOG`. Match case works while **Case sensitive** is off.

## Which caption formats are supported?

ITT, SRT, and CEA-608 captions, in any language. Rename them like any other row; captions with several lines keep one line per text block, so their layout in Final Cut Pro is unchanged. Captions with mixed styling inside a line stay locked so that styling is never lost.

Search captions by language and format with `lg:` and `cf:` — for example `lg:english cf:srt`.

## Why can't I fill some Metadata fields?

Final Cut Pro's format decides which Info fields each item can hold, and **ReEntry Pro** only offers those:

- A **multicam** clip has no Notes field.
- **Camera Name** belongs to the media file, so it is listed once per media file rather than per clip.
- Files older than Final Cut XML **1.2** offer **Notes** only.

An existing value that **ReEntry Pro** cannot locate safely in the file is shown as locked (`This value could not be matched to the file`) and is never changed.

## Does ReEntry Pro warn me about duplicate names?

Yes, for the names Final Cut Pro users most often look up by name: projects in the same event, and compound or multicam clips in the same document. When the preview would create a duplicate, the row shows Final Cut's duplicate stripes and **Same name as N others**. It is a warning only — Final Cut Pro allows duplicates. Search `st:duplicate` lists them.

## Where are my saved operations stored, and can I move them to another Mac?

Saved operations live in a file called `operations.json` in **ReEntry Pro**'s support folder. Use **Open Preference Folder** (from the sidebar's Load menu, or Settings › Operations) to find it. To move your stacks, quit **ReEntry Pro**, copy `operations.json` into the same folder on the other Mac, and open **ReEntry Pro** again.

A saved operation keeps every card exactly as it was, including Applies to, Only when, Match case, and any From List list. A list exported with Export Current Names only matches the file it came from; Pairs and In Order lists work on any file.

## How large a file can ReEntry Pro handle?

Large timelines and libraries with many thousands of rows are fine. On an Apple silicon Mac, a library export of almost 30 MB opens in a couple of seconds, and searching or editing a card updates the preview in a fraction of a second.

## Does ReEntry Pro work offline? Is my data private?

Yes. Renaming runs entirely on your Mac. **ReEntry Pro** does not connect to any server operated by Us, and it does not collect, store, transmit, or track personal or usage data.

See also [Privacy Policy](/privacy).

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

## Why is ReEntry Pro a paid application?

This is a fair and reasonable question. Generating revenue from application development has never been a particular interest or priority; it has always been, first and foremost, a side project undertaken for workflow experimentation. That said, developing software for the Apple ecosystem carries genuine and ongoing costs, not least the annual Apple Developer Programme fee. Given that [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit) is provided entirely free of charge and as open-source software, it seemed only fair to position **ReEntry Pro** as a modest paid application, offering a polished graphical interface — including the operation stack, live preview, Save, and Send — for those users who would rather not engage with the macOS Terminal or are unfamiliar with it.
