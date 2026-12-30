---
title: "Main Window"
icon: octicons/browser-24
---
# Main Window

![Main Window](/assets/rp-main.png)
/// caption
Main Window
///

**ReEntry Pro** opens as a single dark window: an operations sidebar on the left and the item list on the right. The [kind filter](#kind-filter) sits in the toolbar.

## Opening a document

**ReEntry Pro** opens both timeline and library Final Cut Pro XML — a single project export (`.fcpxml`) or a library package (`.fcpxmld`). Bring either into the app in any of these ways:

- `File` → `Open XML…` (++cmd+o++)
- Drag a `.fcpxml` or `.fcpxmld` onto the window
- Drag a timeline or a library out of Final Cut Pro
- Double-click a Final Cut XML file that opens with **ReEntry Pro**

With nothing open, the list area shows a drop zone: Drag and Drop FCP XML, plus a Choose File button.

!!! info "Info"
    The file or library you open is never modified. Save and Send always write a new copy. Suggested Save names add `-ReEntry Pro` to the original stem.

## The item list

Once a document is open, the list shows two columns:

| Column | Shows |
|--------|--------|
| Current Name | The name as it stands now (after any Applies), with a kind icon and a short subtitle |
| New Name | The live preview from your [operation stack](/user-guide/operations) |

A pinned Current Name / New Name header stays visible while you scroll.

The icon beside each name is Final Cut Pro's own glyph for the row's kind. A clip shows its [media type](#clips-and-media-types) and a multicam angle shows the [angle](#multicam-angles) glyph. The subtitle under the name says the kind, then details such as the marker type, the media type, and the project.

- Characters an operation would remove appear in red on Current Name.
- Characters an operation would add appear in green on New Name.
- When a [Marker Type](/user-guide/operations/marker-type) card would change a marker, New Name also shows a green `From → To` type line.

### Selection

- Click a row to tick or untick it.
- ++shift++-click selects a range among the visible rows.
- `Operation` → `Select All Items` selects every visible row.
- `Operation` → `Deselect All Items` clears the ticks.
- Footer buttons Select All and Deselect All do the same.

!!! info "Info"
    Only selected rows that the [kind filter](#kind-filter) and [Search](/user-guide/search) are currently showing can be renamed by the stack. Rows that are hidden keep their selection for later, but they are not renamed until they are visible again.

### Rename by hand

Double-click a row (or choose `Rename…` from its context menu) to edit the New Name field directly.

- ++return++ commits the name (one undo step, like a single-row Apply).
- ++escape++ cancels.
- Leaving the field (Tab or a click outside) commits when the name is valid, otherwise keeps the old name.

!!! info "Info"
    Hand rename works on any visible row, checked or not. It will not rename a row the filter or search is hiding, or a locked caption. A multi-line caption needs one typed line per text block — use Option-Return for a new line. See also [Captions](#captions) below.

### Duplicate names

![Duplicate Names](/assets/rp-main-02.png)
/// caption
Duplicate Names
///

**ReEntry Pro** warns you when the preview is about to give something the same name as another item Final Cut Pro users usually find by name. It is a warning only: `Apply` still works, because Final Cut Pro allows duplicate names.

#### What is checked

| Kind | Clashes with |
|------|--------------|
| Projects | Another project in the same event |
| Compound clips | Another compound clip in the same document |
| Multicam clips | Another multicam clip in the same document |
| [Multicam angles](#multicam-angles) | Another angle of the same multicam clip |

Markers, marker notes, clips, synchronised clips, captions, and Metadata are never checked. Final Cut Pro is happy with many markers or clips sharing one name, so a warning there would only be noise.

#### When a row is marked

A row is marked only when all of these are true:

1. It is one of the kinds above.
2. It is selected and shown, so the stack is renaming it.
3. Its New Name is different from its current name.
4. That New Name matches another item it is checked against. Letter case and accents are ignored, so `Promo` and `PROMO` clash.

The other item can be one the stack is also renaming, or one keeping its current name. Only the row that is changing is marked; the item it clashes with is not.

!!! info "Info"
    Duplicates already in the file are not flagged. If two projects in an event are both called `Promo` when you open the file, nothing is marked until a card renames one of them.

#### What you see

A marked row shows Final Cut Pro's striped duplicate tile behind its New Name, and an orange note under it, such as `Same name as 1 other` or `Same name as 3 others`. The number counts every other item with that name, changing or not.

#### Finding them with st:duplicate

Type `st:duplicate` in Search to list only the marked rows. The preview does not change while you search: every selected row is still planned, and `st:duplicate` only narrows what the list shows.

!!! warning "Warning"
    `Apply` renames only the rows the list shows. With `st:duplicate` in Search, `Apply` renames just the marked rows. Clear Search first if you want to apply the whole stack.

#### Example

A library has 11 projects, `Demo_01` to `Demo_11`, in one event, and compound clips `Interview`, `Interview 1`, and `Interview 2`.

| Stack | Marked rows | Note |
|-------|-------------|------|
| Find & Replace `_02` → `_01`, with only `Demo_02` selected | `Demo_02` (New Name `Demo_01`) | `Same name as 1 other` |
| Regular Expression ` \d$` → nothing, on every compound clip | `Interview 1` and `Interview 2` (both become `Interview`) | `Same name as 2 others` |
| Rename To `Demo`, on every project | All 11 projects | `Same name as 10 others` |
| Number Sequence on every project | None | Each name is unique |

`Demo_01` and `Interview` are not marked in the first two rows, because their names are not changing.

#### Clearing the warning

Change the preview so each new name is unique: add a [Number Sequence](/user-guide/operations/number-sequence) card after the one that made the clash, change the card's text, or narrow it with Applies to or Only when so it no longer reaches one of the rows. Once you `Apply`, the names are no longer a preview, so the marks go away.

## Kind filter

The toolbar filter (and the Filter menu) shows All Items or one kind at a time. Each row in the filter popover shows a count. The All Items count is the total of the kinds below it, so [hidden markers](#hidden-markers) and empty Metadata fields are left out. The counts do not change when you search. Every launch starts on All Items.

| Kind | Shortcut | Lists | Search |
|------|----------|-------|--------|
| All Items | ++cmd+0++ | Every kind | |
| Marker Names | ++cmd+1++ | The names of markers, with their type (Standard, To Do, Completed, Chapter) | `kd:marker name` |
| Marker Notes | ++cmd+2++ | The notes of markers | `kd:note` |
| Projects | ++cmd+3++ | Projects | `kd:project` |
| Clips | ++cmd+4++ | Clips in the browser and on timelines, of every [media type](#clips-and-media-types) | `kd:clip` |
| Compound Clips | ++cmd+5++ | Compound clips: one row each, covering every use in the browser and on timelines | `kd:compound` |
| Multicam | ++cmd+6++ | Multicam clips, one row each for every use, and their [angles](#multicam-angles) | `kd:multicam` |
| Synchronized Clips | ++cmd+7++ | Synchronised clips | `kd:sync` |
| Captions | ++cmd+8++ | The on-screen text of [captions](#captions) | `kd:caption` |
| Metadata | ++cmd+9++ | The Info fields of clips and media files ([Metadata](#metadata)) | `kd:metadata` |

!!! info "Info"
    In Final Cut Pro, a compound or multicam clip has one name wherever it is used: renaming it in the browser or on a timeline renames every use. **ReEntry Pro** does the same, so each is one row, and renaming it renames every use. A clip or synchronised clip on a timeline can have a name of its own, so each of its uses is a row of its own.

Within a kind, Search narrows further: `kd:audio` or `kd:still` within Clips, `kd:angle` within Multicam, `kd:reel` within Metadata. See also [Search › Kind](/user-guide/search/#kind).

!!! info "Info"
    A card's [Applies to](/user-guide/operations/#applies-to) and [Only when](/user-guide/operations/#only-when) fields only narrow further inside that card. They never reach rows the kind filter or search has already hidden.

## Search

The search field sits above the list. Press the `i` button for a quick cheat sheet of short codes. The full reference lives on [Search](/user-guide/search).

## Status bar and footer

Above the footer, the status bar always shows the running task (with progress), a short result, or a document and selection summary. A problems count opens the problems sheet for selected rows that will not rename.

Footer controls:

| Control | Role |
|---------|------|
| Clear | Closes every open document and empties undo |
| Select All / Deselect All | Selection among visible rows |
| Apply (++cmd+s++) | Commits the preview in the open document |
| Save (++shift+cmd+s++) | Writes a new XML file |
| Send to Final Cut Pro (++option+cmd+s++) | Writes a renamed copy and opens it in Final Cut Pro |
| Send to Final Cut Pro as New Copy (++option+shift+cmd+s++, or ++option++-click Send) | The same, as a new event beside the original |
| ? | Help for Send |

### Apply, Save, and Send

```mermaid
flowchart LR
    Opened["The file you opened<br/>never changes"] -.->|"Open"| Preview["New Name<br/>preview"]
    Preview -->|"Apply"| Applied["Applied in the<br/>open document"]
    Applied -->|"Save"| File["A new file<br/>where you choose"]
    Applied -->|"Send"| Send["A renamed copy<br/>in Final Cut Pro"]
    Applied -->|"New Copy"| Copy["A new event<br/>beside the original"]
```

Apply commits the New Name preview (and any Marker Type changes) into the open document. Nothing is written to disk yet. You can Undo / Redo those batches from the Edit menu.

Save writes a new `.fcpxml` or `.fcpxmld`. The save panel offers a Format menu: Final Cut Pro Bundle (`.fcpxmld`) <span class="md-badge">Default</span> or Final Cut Pro XML (`.fcpxml`). Final Cut XML older than 1.10 cannot be saved as a bundle, so it starts on Final Cut Pro XML. If a newer preview is waiting after an earlier Apply, Save asks whether to apply that preview too.

Send to Final Cut Pro writes a renamed copy and opens it in Final Cut Pro. Only documents that actually have renamed items are sent, so Final Cut Pro does not import an unchanged timeline again.

Send to Final Cut Pro as New Copy does the same, and adds the date and time (to the second) and ReEntry Pro to the name of each event that changed, such as `Shoot Day (1214-143005-ReEntry Pro)`. Final Cut Pro then imports it as a new event beside the original, with every change. The projects in the event keep the names you gave them. Use it when changes to To Do markers or Info fields do not come back into the library they came from. To change only names, use Send to Final Cut Pro, which adds nothing to any name. Hold ++option++ to change the footer's Send button to `Send as New Copy`. See also [Troubleshooting › Changes do not come back into Final Cut Pro](/troubleshooting/#changes-do-not-come-back-into-final-cut-pro).

!!! info "Info"
    A timeline exported on its own has no event, so when something inside it changed, Send to Final Cut Pro as New Copy adds the date and time to the project's name instead.

!!! info "Info"
    Apply, Save, and Send stay unavailable while a task is running. Send also needs Final Cut Pro installed on your Mac.

!!! info "Info"
    Quitting, closing the main window, or Clear asks first when you have applied names or marker types that have not yet been saved or sent.

### Export Rename Report

`File` → `Export Rename Report…` (++shift+cmd+e++) writes a CSV of every item you have applied since the file was opened — Document, Project, Kind, Original Name, New Name, Original Type, New Type, and Timecode. Applied changes only, so the report matches what Save and Send write.

### Export Current Names

`File` → `Export Current Names…` (++option+shift+cmd+e++) writes a CSV of the rows in the list now (kind filter and Search decide which) — ID, Document, Project, Kind, Current Name, and New Name. Edit only the New Name column in a spreadsheet, then Import the file into a [From List](/user-guide/operations/from-list) card.

!!! info "Info"
    Exported lists match each row by ID and current name. If you rename a row after exporting, or change Current Name in the sheet, that line is left unchanged on Import.

## Hidden markers

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, the kind counts, numbering, and renames unless Search includes `st:hidden`.

!!! info "Info"
    The open status mentions how many hidden markers were left out. See also [Search › Status](/user-guide/search/#status).

## Clips and media types

Every clip is listed under Clips, whatever it plays. Its icon and subtitle show the media type, read from the media file:

| Media type | Example | Search |
|------------|---------|--------|
| Video with Audio | A camera clip with sound | `kd:av` |
| Video Only | A clip with no sound | `kd:videoonly` |
| Audio Only | Music, a sound effect, a voice-over | `kd:audio` |
| Still Image | A `.jpg`, `.png`, or single-layer `.psd` | `kd:still` |
| Layered Graphic | A Photoshop file with several layers | `kd:layered` |

`kd:video` finds both kinds of video, and `kd:image` finds still images and layered graphics.

!!! info "Info"
    A layered graphic is renamed as one item; its layers are never listed. A clip whose media is not described in the file, or a generator, shows the plain Clips icon and has no media type.

## Multicam angles

The angles of each multicam clip (A, B, C, and so on) are listed under Multicam, with the multicam clip's name in their subtitle. Search `kd:angle` lists them alone; `kd:multicam -kd:angle` leaves them out.

Renaming an angle changes only its name. Clips in a project pick their angle by an internal ID, never by name, so nothing else changes.

!!! info "Info"
    An angle's name is not Final Cut Pro's Camera Angle Info field. When Final Cut Pro builds a multicam clip, it copies each angle's name into the Camera Angle of the clips inside that angle; after that, the two are separate. See also [Metadata](#metadata).

## Captions

Caption rows show the on-screen text, one line per text block. Renames — by the stack or by hand — keep each line in place so layout and styling stay intact. Operations that trim ends or change case work on each line and never remove a line break.

!!! info "Info"
    Captions with mixed styling, or captions **ReEntry Pro** cannot safely rewrite, stay locked. A rename that would change how many lines a multi-line caption has is listed as a problem and skipped. Hand rename a multi-line caption with one line per block (Option-Return for a new line); empty lines are refused.

## Metadata

Metadata (++cmd+9++) lists Final Cut Pro Info fields for clips: Notes, Reel, Scene, Take, Camera Angle, and Camera Name (on the media file). Empty fields appear only when Search includes `st:empty`. Renaming fills a value in place, or adds one where Final Cut expects it when the field was empty.

The clips inside a multicam clip's angles are Final Cut Pro's own copies of the browser clips, with Info fields of their own. Their rows say which multicam clip and angle they belong to, such as Camera Angle · Cam 1 · Interview › A, and Search `in:multicam` lists them alone. Changing a copy never changes the browser clip, and the other way round.

!!! info "Info"
    What you can fill depends on the clip and the XML version: for example, a multicam has no Notes, and older exports may list Notes only. An empty field shows No value in grey, or Inherits “…” when the media the clip plays has a value; filling it in gives the clip a value of its own. See also [Search › Status](/user-guide/search/#status) and the Info tags under [Metadata Tags](/user-guide/metadata-tags).

## Cache

`File` → `Show Cache` reveals the cache folder **ReEntry Pro** uses for temporary copies and Send files.

`File` → `Clean Cache` (++cmd+k++) removes cache items that are not in use by an open document. At launch, items older than one day are cleared automatically.

!!! info "Info"
    Clean Cache never deletes a file an open document still needs, and it waits if a task is running. Recent Send copies are kept briefly so Final Cut Pro can finish importing them.
