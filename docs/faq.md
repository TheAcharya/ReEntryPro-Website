---
title: "FAQ"
icon: octicons/question-24
---
# Frequently Asked Questions

## What does ReEntry Pro do?

**ReEntry Pro** renames markers, notes, projects, clips, compound clips, multicam clips, synchronised clips, and captions inside Final Cut Pro XML on your Mac. Open a timeline or library export, build an [operation stack](/user-guide/operations), preview New Name, then Apply, Save, or Send.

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

Marker Names, Marker Notes, Projects, Clips, Compound Clips, Multicam, Synchronized Clips, and Captions. Use the [kind filter](/user-guide/main-window/#kind-filter) (++cmd+0++ through ++cmd+8++) to show one kind at a time.

Events, keywords, titles, gaps, angles, and assets are left alone.

## What is the operation stack?

The left sidebar holds ordered rename cards that run **top to bottom**. Each card sees the name the card above produced. You can turn cards off, narrow them with Applies to, and Save / Load named stacks.

Modes include Find & Replace, Regular Expression, Trim, Prefix, Suffix, Rename To, Change Case, Number Sequence, and Marker Type.

See also [Operations](/user-guide/operations).

## What are Metadata Tags?

Metadata Tags such as `[Name]`, `[Clip Name]`, and `[Project]` let you mix Final Cut metadata with ordinary text in Prefix, Suffix, Find & Replace's replacement, Number Sequence's base name, and Rename To.

If a tag has no value for a row, that card leaves the name unchanged rather than writing half a name.

See also [Metadata Tags](/user-guide/metadata-tags).

## How does Search work?

The search field narrows which rows you see — and therefore which rows the stack can rename. Type free words, or short codes such as `nm:`, `kd:`, and `st:`. Press the `i` button in the field for a compact cheat sheet inside the app.

See also [Search](/user-guide/search).

## How are captions handled?

Caption rows show the on-screen text, one line per text block. Renames keep each line in place so layout and styling stay intact. Captions with mixed styling, or captions **ReEntry Pro** cannot safely rewrite, stay locked. Hand rename is not offered for multi-line captions.

See also [Captions](/user-guide/main-window/#captions).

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
