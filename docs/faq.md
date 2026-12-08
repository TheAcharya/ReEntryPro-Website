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

Events, keywords, titles, gaps, angles, and assets are left alone.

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

The same codes as [Search](/user-guide/search): `nm:`, `cn:`, `ev:`, `pj:`, `cl:`, `in:`, `nt:`, `re:`, `sc:`, `tk:`, `an:`, `cm:`, `kd:`, `mk:`, `rl:`, `lg:`, `cf:`, `st:`, and free text, with `|` for OR and `-` to exclude.

Only when is tested on each row **before** the stack runs (Current Name), so it does not see New Name changes from cards above. Prefer `cn:` / `nm:` when you mean the Current Name; use Search when you want to hide rows from every card at once.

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

Number Sequence only counts rows that card still reaches after Applies to, Only when, Search, the kind filter, and selection. Skipped kinds and non-matching Only when rows do not consume a number. Turn on **Restart for each project** only when you want each project to start again from Start.

See also [Number Sequence](/user-guide/operations/number-sequence) and [Troubleshooting](/troubleshooting/#number-sequence-skipped-numbers--restarted-oddly).

## How are captions handled?

Caption rows show the on-screen text, one line per text block. Renames keep each line in place so layout and styling stay intact. Captions with mixed styling, or captions **ReEntry Pro** cannot safely rewrite, stay locked. Hand rename a multi-line caption with one line per block (Option-Return for a new line).

See also [Captions](/user-guide/main-window/#captions).

## What is Metadata (⌘9)?

**Metadata** lists Final Cut Pro Info fields — Notes, Reel, Scene, Take, Camera Angle, and Camera Name — so you can rename or fill them like other rows. Empty fields appear only with `st:empty` in Search.

See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Why are some markers missing from the list?

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, the kind counts, numbering, and renames unless Search includes `st:hidden`.

See also [Hidden markers](/user-guide/main-window/#hidden-markers).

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

No. **ReEntry Pro** is built and optimised exclusively for Apple Silicon.

## Why is ReEntry Pro only available on the latest macOS versions?

**ReEntry Pro** requires macOS 26.0 or later, owing to Apple's policy of restricting new software features and frameworks to their most recent operating system releases. Whilst these features may technically function on older systems, Apple provides no official support for such compatibility, which presents considerable challenges for developers who must then choose between implementing extensive workarounds or confining support to older OS versions.

As an independent developer, we have elected to support the current major release of macOS, so as to avoid the complexities and time-consuming nature of such workarounds. This is a matter of practicality and efficiency, and is in no way a reflection of any lack of effort or dedication on our part.

## Was AI and LLMs used in the development of ReEntry Pro?

Yes, though the extent varied across different parts of the application. Reading Final Cut Pro XML relies on [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), which was developed with substantial assistance from various large language models. The rest of the application was also developed with AI and LLM tools used alongside conventional review and testing.

In short, AI played a meaningful role throughout the development process. All changes are reviewed and tested before release.

## Why is ReEntry Pro a paid application?

This is a fair and reasonable question. Generating revenue from application development has never been a particular interest or priority; it has always been, first and foremost, a side project undertaken for workflow experimentation. That said, developing software for the Apple ecosystem carries genuine and ongoing costs, not least the annual Apple Developer Programme fee. Given that [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit) is provided entirely free of charge and as open-source software, it seemed only fair to position **ReEntry Pro** as a modest paid application, offering a polished graphical interface — including the operation stack, live preview, Save, and Send — for those users who would rather not engage with the macOS Terminal or are unfamiliar with it.
