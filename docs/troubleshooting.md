---
title: "Troubleshooting"
icon: octicons/tools-24
---
# Troubleshooting

Below, you will find a comprehensive list of common issues users may encounter, accompanied by solutions to resolve them.

If you are still stuck after following these steps, open the logs (`Help` → `Open Logs`) and retain the log files from the Logs folder when seeking further help.

## How to access the logs in ReEntry Pro?

To access the logs for **ReEntry Pro**, navigate to the `Help` menu and select `Open Logs`.

This opens the Logs folder in Finder. Application activity is written to `reentry_log.txt`. When a document is opened or parsed, **ReEntry Pro** may also write `openfcpxmlkit_log.txt` in the same folder.

!!! info "Info"
    Both files live under Application Support for **ReEntry Pro**. Share them only if you are comfortable doing so when requesting support — they may include timeline and file names from your machine.

See also [Settings › Open Preference Folder](/user-guide/settings/#open-preference-folder).

## Drop a Final Cut Pro XML file or library

**ReEntry Pro** expects a timeline or library export — a `.fcpxml` / `.fcpxmld` file, or a timeline or library dragged from Final Cut Pro.

You will see an alert such as `Drop a Final Cut Pro XML file or library export.` or `Drop a timeline or library from Final Cut Pro, or an .fcpxml / .fcpxmld file.` when the drop or pasteboard has nothing usable.

1. Export XML from Final Cut Pro, or drag a timeline or library from Final Cut Pro onto the window.
2. Or use `File` → `Open XML…` (++cmd+o++) / Choose File on the drop zone.

See also [Main Window › Opening a document](/user-guide/main-window/#opening-a-document).

## This file could not be opened

If a file cannot be read as Final Cut Pro XML, **ReEntry Pro** shows an alert naming the file and reason. The status bar uses a failure tone.

1. Re-export the timeline or library from Final Cut Pro.
2. Confirm the file is not truncated or a non-XML document.
3. Open the logs (`Help` → `Open Logs`) if it keeps failing.

!!! info "Info"
    When several files are opened together and some fail, successful documents stay open. The alert lists each failed file. The status bar may read `Opened N items · M file(s) could not be opened`.

## No matching items / nothing to show

The list shows No matching items or the status bar says Nothing to show when Search or the kind filter hides every row. No item types selected means the filter has no kinds ticked.

1. Clear the search field.
2. Press ++cmd+0++ for All Items, or choose the kind you need (++cmd+1++–++cmd+9++).

See also [Search](/user-guide/search) and [Main Window › Kind filter](/user-guide/main-window/#kind-filter).

## Hidden markers are missing from the list

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, kind counts, numbering, and renames unless Search includes `st:hidden`.

The open status may mention how many hidden marker rows were left out.

Type `st:hidden` in Search when you need to see or rename them.

See also [Search › Status](/user-guide/search/#status) and [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers).

## Empty Metadata fields are missing from the list

Empty Info fields (Reel, Scene, Take, and so on) stay out of the list unless Search includes `st:empty`.

1. Press ++cmd+9++ for Metadata, or use All Items.
2. Type `st:empty` (optionally with `kd:reel`, `kd:scene`, and so on).

See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Events, titles, or keywords are not in the list

**ReEntry Pro** does not list events, titles, generators, keywords, keyword or smart collections, folders, effects, transitions, or gaps, so they cannot be renamed here. Rename them in Final Cut Pro. See also [FAQ › Why doesn't ReEntry Pro rename events, titles, or keywords?](/faq/#why-doesnt-reentry-pro-rename-events-titles-or-keywords)

## A clip shows the plain Clips icon

A clip's icon shows its media type: video with audio, video only, audio only, still image, or layered graphic. A clip keeps the plain Clips icon, and Search `kd:audio`, `kd:still`, and the like do not find it, when the file does not describe its media, or when it holds a generator rather than media.

It is still listed under Clips and can be renamed like any other clip. See also [Main Window › Clips and media types](/user-guide/main-window/#clips-and-media-types).

## A Metadata field cannot be filled

| Situation | Why |
|-----------|-----|
| A multicam clip has no Notes row | Final Cut Pro's format gives a multicam clip no Notes field |
| Only Notes is listed | The file is older than Final Cut XML 1.2 |
| Camera Name is not on the clip | Camera Name belongs to the media file, so it is listed once per media file |
| The value is locked with `This value could not be matched to the file` | **ReEntry Pro** could not locate it safely in the file, so it never changes it |
| A value cannot be emptied | A value is never cleared; rename it to something else instead |

Type `st:empty` in Search to list empty fields that can be filled. See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Search ignored my words after a short code

A short code keeps reading until the next code, so words after it become part of its value. `kd:reel A001` looks for a kind called “reel A001” and finds nothing.

- Put free words before codes: `A001 kd:reel`.
- Or quote the code's value: `kd:"reel" A001`.

See also [Search › Words before codes](/user-guide/search/#words-before-codes).

## Searching for either value, or any value, is not working

| Rule | Example |
|------|---------|
| OR works inside one code or word; two separate codes must both match | `kd:reel kd:scene` finds nothing; write the two values in one code with a pipe between them |
| `*` means "has any value" only as a code's whole value | `sc:*`; on its own, `*` searches for an asterisk |
| Inside quotes, the pipe and `*` are ordinary characters | A quoted value is one value |

See also [Search › Either one](/user-guide/search/#either-one) and [Search › Has a value](/user-guide/search/#has-a-value).

## Searching for angles does not find Camera Angle rows

`kd:angle` finds multicam angles, listed under Multicam. Camera Angle is an Info field: find its rows with `kd:camera angle` or `kd:camera`, and search its values with `an:`.

## An operation didn’t change this row

| Cause | Fix |
|-------|-----|
| The card is switched off | Turn its switch on |
| [Applies to](/user-guide/operations/#applies-to) leaves out that kind | Tick the kind, or choose All Items |
| [Only when](/user-guide/operations/#only-when) does not match the row | Write it against the Current Name; it is tested before any card runs |
| The row is not ticked, or the kind filter or Search hides it | Tick it, press ++cmd+0++, or clear Search |
| A Metadata Tag has no value for the row | A grey note such as No Project says which; see also [A Metadata Tag has no value for this row](#a-metadata-tag-has-no-value-for-this-row) |
| The card's text is not in the name | For Find & Replace and Regular Expression, nothing matched |

## A Metadata Tag has no value for this row

Under New Name you may see a grey note such as No Project, No Clip Name, or No Timecode. That card left the name alone rather than writing half a name.

1. Remove or change the tag, or use tags that exist for that kind of row.
2. Or accept the pass-through — it is not a blocking problem.

See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

## Name cannot be empty / contains invalid characters

If a preview would leave a name blank, or includes illegal control characters, that row is listed as a problem and skipped by Apply. Other selected rows still rename.

Adjust the stack so names are not empty, or deselect the problem rows.

## Name cannot have line breaks

Only captions and marker notes can have several lines. If the stack would add a line break to any other row, such as a clip, marker, or project, that row is listed as a problem and skipped by Apply. Other selected rows still rename.

This usually comes from a [From List](/user-guide/operations/from-list) entry in double quotes that runs across lines. Remove the line break from the new name, or deselect the problem rows.

## Invalid regular expression

A [Regular Expression](/user-guide/operations/regular-expression) card with a bad pattern marks affected rows with `Invalid regular expression` and stops for those rows.

Fix the pattern, turn the card off, or deselect those rows. Use [Find & Replace](/user-guide/operations/find-replace) when you do not need a regular expression.

## A regular expression matched at every line

In a caption or note with several lines, `^` and `$` match at the start and end of each line, as in a text editor. To match the very start or end of the whole text, use `\A` and `\z` instead. `\s` also matches line breaks, so `\s+` can join a caption's lines — use ` {2,}` to tidy runs of spaces.

## Match case is greyed out

`Match case` on [Find & Replace](/user-guide/operations/find-replace) works only while `Case sensitive` is off. With `Case sensitive` on, only text in exactly the same letter case is found, so there is no other case to copy. Turn `Case sensitive` off to use Match case.

## Number Sequence skipped numbers or restarted oddly

| What you see | Why | What to do |
|--------------|-----|------------|
| Some rows have no number | Applies to, Only when, Search, or the kind filter leaves them out | Widen them if those rows should be numbered |
| A gap in the numbers | A row whose Base name tag has no value (a grey note such as No Project) keeps its name but still takes a number | Set Only when to that tag's code with `*`, such as `pj:*` |
| Numbers start again partway | `Restart for each project` is on | Turn it off for one count across projects |
| Numbers follow a different order | Order is `File Order` or Timeline Order | Choose the other order |

See also [Number Sequence](/user-guide/operations/number-sequence).

## Marker type could not be matched to the file

A [Marker Type](/user-guide/operations/marker-type) card can only retarget markers Final Cut wrote as self-closing tags. Markers that cannot be matched safely stay as a problem: `Marker type could not be matched to the file`.

Skip those markers, or change type only on ordinary Standard / To Do / Completed / Chapter markers.

## Changes do not come back into Final Cut Pro

You change markers to To Do, or change Info fields such as Scene or Take, then use Send to Final Cut Pro or import the saved file into the library it came from. Final Cut Pro may not ask Replace or Keep Both, Keep Both may bring nothing in, or Replace may update the clips in the browser but not those on the timeline.

This comes from how Final Cut Pro imports into a library that already has the items. It matches the incoming event and project to the existing ones by name, and takes only the changes it counts. It counts names, Completed markers, and Chapter markers, but not a change to To Do or a change to an Info field. **ReEntry Pro** writes these changes exactly as Final Cut Pro does, and the same file shows every change when imported into a new library.

| Situation | Final Cut Pro |
|-----------|---------------|
| Names, Completed, or Chapter changed | Asks Replace or Keep Both, and brings the changes in |
| Only To Do or Info fields changed, Keep Both | Brings nothing new in |
| Only To Do or Info fields changed, Replace | Updates the clips in the browser, not those on the timeline |
| Send to Final Cut Pro as New Copy | Brings every change in, as a new event beside the original |
| A timeline export, not the library | Brings the changes in as a new project, in a new event named for the date |
| A new library | Brings every change in |

```mermaid
flowchart TD
    Start["Bring changes into<br/>Final Cut Pro"] --> Library{"Same library<br/>it came from?"}
    Library -- "No" --> Any["Send or Save:<br/>every change<br/>comes in"]
    Library -- "Yes" --> Kind{"To Do markers<br/>or Info fields<br/>changed?"}
    Kind -- "No" --> Send["Send, then<br/>choose Replace"]
    Kind -- "Yes" --> NewCopy["Send as<br/>New Copy"]
```

To get every change into Final Cut Pro, use `File` → `Send to Final Cut Pro as New Copy` (++option+shift+cmd+s++), or hold ++option++ and click `Send as New Copy` in the footer. **ReEntry Pro** adds the date and time (to the second) and ReEntry Pro to the name of each event that changed, such as `Shoot Day (1214-143005-ReEntry Pro)`, so Final Cut Pro imports it as a new event and leaves the original as it was. The projects in the event keep the names you gave them. A timeline exported on its own has no event, so its project gets the date and time instead. You can also import the saved file into a new library (`File` → `New` → `Library…`, then `File` → `Import` → `XML…`).

## Same name as other projects or clips

Rows with Final Cut's duplicate stripes and a `Same name as N others` note would end up with the same name as another project in their event, or another compound clip, multicam clip, or angle of the same multicam clip. Search `st:duplicate` lists them.

This is a warning only. `Apply` still works, because Final Cut Pro allows duplicate names. Add a Number Sequence card, or change the card that made the clash, if you want unique names.

If `st:duplicate` finds nothing when you expect it to, remember that only rows the preview is renaming are marked. Duplicates already in the file, and markers or clips with the same name, are never marked. See [Main Window › Duplicate names](/user-guide/main-window/#duplicate-names) for the full rules and an example.

## Caption has mixed styling / text could not be matched

Captions with mixed styling, or captions whose on-screen text **ReEntry Pro** cannot safely locate in the file, stay locked. They appear as problems when a card would change them.

1. Leave those captions alone, or rebuild them as plain text in Final Cut Pro and re-export.
2. Deselect them before Apply if the rest of the stack is ready.

!!! info "Info"
    Operations cannot flatten mixed caption styling.

See also [Main Window › Captions](/user-guide/main-window/#captions).

## Caption needs several lines

A multi-block caption must keep one line per text block. The problems sheet may say `Caption needs N lines, one per text block`.

Use an [operation](/user-guide/operations) that keeps the same number of lines, or hand rename with one typed line per block (Option-Return for a new line). Empty lines are refused.

## Selected items will not be renamed

The status bar problems count opens a sheet listing selected rows that will not rename (locked captions, empty names, invalid patterns, and similar).

When Apply, Save, or Send would rename some rows and skip others, **ReEntry Pro** may ask Proceed with Warnings?

- Fix or deselect the problem rows, then try again.
- Or proceed to rename the rows that can change. The status bar reports how many were applied and how many were skipped.

## No Changes to Save

You may see `The current operation would not change any selected names.` when Apply has nothing to do.

1. Confirm the right rows are selected and visible (kind filter and [Search](/user-guide/search)).
2. Check that cards are on, and that [Applies to](/user-guide/operations/#applies-to) includes those kinds.
3. Adjust the stack until New Name differs from Current Name.

## Applies to left clips alone (or markers alone)

Applies to only narrows kinds for that card. If you ticked Marker Names, clips pass through unchanged. Marker Type has no Applies to — use Only when (`mk:chapter`) or Search / the kind filter instead.

Number Sequence and From List (In Order) number or list only the rows they apply to, so a narrow Applies to also changes how many numbers are consumed.

## Search and Only when seem to do the same thing

They share short codes, but they are not interchangeable.

| Symptom | Likely cause |
|---------|----------------|
| Other rows vanished from the list | You typed the code in Search, not Only when |
| Other cards also stopped renaming those rows | Search hides them from the whole stack |
| One card skipped rows but the list still shows them | That card’s Only when did not match (or Applies to excluded the kind) |
| A saved operation “forgot” the filter | Search is never saved; put the filter in Only when on the card |

Remember: Only when is tested on the Current Name before the stack runs — not on the New Name preview. A Find & Replace that changes `TEMP` to `FINAL` does not make a later Only when `nm:FINAL` match that row in the same Apply.

See also [Operations › Only when](/user-guide/operations/#only-when) and [FAQ › Search vs Only when](/faq/#what-is-the-difference-between-search-and-only-when).

## Only when matched the wrong rows / no rows

1. Confirm the query uses the same short codes as [Search](/user-guide/search) (`mk:todo`, `sc:*`, `nm:temp|tmp`, and so on).
2. Remember Only when sees the name before earlier cards run — write the condition against Current Name.
3. Empty Only when means every row the card already reaches (after Applies to, selection, and Search).
4. Press the `i` button beside Only when for the in-app cheat sheet.

## Only when used New Name from a card above

It does not. Only when always tests the Current Name (and the row’s other fields) as they are before the stack runs. If Find & Replace turns `TEMP` into `FINAL`, a later Only when `nm:FINAL` still fails for that row in the same Apply. Put the condition on the original text, or Apply first, then run a second stack against the new Current Names.

## Search hides rows that other cards still need

For example, typing `mk:chapter` in Search leaves only chapter markers, and it hides every other row from every card. Clear Search (or widen it), then put `mk:chapter` in Only when on the card that should be chapter-only. Leave Only when empty on cards that should still touch every selected row.

## Empty Metadata / hidden markers never appear for Only when

`st:empty` and `st:hidden` rows stay out of the list unless Search includes those codes. Type `st:empty` or `st:hidden` in Search first so the rows exist to select, then set Only when (for example `kd:reel st:empty`) on the card.

## Saved operation ignored my Search filter

Search is never stored with a saved operation. Put lasting filters in each card’s Only when (and Applies to), then Save the stack again.

## Cannot rename a row by hand

| Cause | Fix |
|-------|-----|
| The row is hidden by the kind filter or Search | Show it: press ++cmd+0++ or clear Search |
| The caption is locked (mixed styling) | It cannot be renamed; see also [Caption has mixed styling](#caption-has-mixed-styling-text-could-not-be-matched) |
| A caption with several text blocks has the wrong number of lines, or an empty line | Type one line per block, with ++option+return++ between them |
| The typed name is empty or has invalid characters | Type a name with visible characters |

See also [Main Window › Rename by hand](/user-guide/main-window/#rename-by-hand).

## Option-Return does not add a new line

Only captions can have several lines. When you rename any other row by hand, the name stays on one line and ++option+return++ does nothing. Line breaks pasted into those rows become spaces.

## Undo does not undo what I expected

| Where you are | ++cmd+z++ and ++shift+cmd+z++ |
|---------------|-------------------------------|
| The list, or anywhere outside a text field | Undo and redo whole Applies and renames by hand, up to 100 each |
| Typing in a field (Search, a card, Settings, Save Operation) | Undo and redo the typing only; never a rename |

See also [Keyboard Shortcuts › Edit Menu](/user-guide/keyboard-shortcuts/#edit-menu).

## Add Operation is greyed out

A stack holds up to 50 cards. At 50, Add Operation dims; remove a card to add another. A saved operation with more than 50 cards still loads in full.

## The last card cannot be removed

A stack always keeps at least one card, so the last card has no remove button. To start again, press `Reset` on the card, change its operation type, or switch it off.

## Saved operations, Load, and the preference folder

- Saving a stack with a name that already exists asks before replacing.
- Load with unsaved card changes asks before replacing the live stack.
- Renaming in Settings refuses a name already in use.
- Delete in Settings asks for confirmation; the live sidebar stack is unchanged.

Use Open Preference Folder (from Load, or from `Settings` → `Operations`) to back up `operations.json` before experimenting.

See also [Operations › Saved operations](/user-guide/operations/#saved-operations) and [Settings › Operations](/user-guide/settings/#operations).

## From List left a row unchanged

A [From List](/user-guide/operations/from-list) card leaves a row alone when:

| Cause | What to check |
|-------|---------------|
| In Order: the list ran out | The row shows No list entry; add lines, or narrow the rows |
| Pairs: no old name matches | The old name must equal the whole name as the cards above left it |
| Exported Current Names: the line no longer matches | The row was renamed after the export, or ID or Current Name was edited in the sheet |
| The new name is blank or the same as the current name | Fill in New Name in the list |

Check the card's status line. For exported lists, edit only New Name in the spreadsheet — see also [Main Window › Export Current Names](/user-guide/main-window/#export-current-names).

## From List's status line is orange

The status line under Names turns orange when part of the list cannot be used. Each part names the cause:

| Status says | What it means | What to do |
|-------------|---------------|------------|
| N lines cannot be used | A Pairs line has no old name or no separator, or an exported line has no ID | Fix those lines, or set List to the type you meant |
| N repeated (the first is used) | The same old name (or ID) appears more than once | Remove the extra lines; only the first is used |
| N don't match their rows' current name | Those rows were renamed after the export, or the Current Name column was edited | Edit only New Name; export again if the rows have changed since |
| N already applied (grey) | Those rows already have their New Name, for example after Apply | Nothing: the list has done its work |
| `An exported list needs its header row: ID, Current Name, New Name.` | List is set to Exported Current Names, but the header row is missing | Keep the first row of the exported file, or set List to `Automatic` |

!!! info "Info"
    If a list is read as the wrong type — for example one name per line containing commas is read as Pairs — choose the type yourself in the List menu instead of Automatic.

## Cannot Import This File

Import… on a [From List](/user-guide/operations/from-list) card reads text files only. You may see:

| Message | Cause |
|---------|-------|
| `This file is not text ReEntry Pro can read. Save it from your spreadsheet as CSV UTF-8 or as tab-separated text.` | The file is a spreadsheet document (such as `.numbers` or `.xlsx`) or another non-text file |
| `This file is too large for a list. A list can be up to 20 MB.` | The file is larger than 20 MB |

1. In Numbers, choose `File` → `Export To` → `CSV…`. In Excel, choose `File` → `Save As…` and pick CSV UTF-8.
2. Import the `.csv` file. Tab-separated `.tsv` and plain `.txt` files work too.
3. Or copy the cells in your spreadsheet and paste them straight into the card's Names field.

## My spreadsheet changed the names

Spreadsheet apps sometimes change what you type in New Name. They can drop leading zeros (`007` becomes `7`), turn values such as `1-2` into dates, show long numbers in scientific notation, or remove spaces at either end. **ReEntry Pro** imports exactly what the file contains, so a changed value becomes the new name.

1. Before typing, select the New Name column and set its format to Text.
2. Check a few names in the exported CSV with TextEdit before importing.
3. Compare the New Name preview in **ReEntry Pro** before you Apply — nothing is written until you Apply and Save.

!!! info "Info"
    Names that start with `=`, `+`, or `@` are written with a leading apostrophe so a spreadsheet shows them as text rather than a formula. **ReEntry Pro** removes that apostrophe again on import, so such names come back exactly.

## Export Current Names is unavailable

`File` → `Export Current Names…` (++option+shift+cmd+e++) exports the rows in the list right now. It stays unavailable when the list is empty — no document is open, or the kind filter and Search hide every row — and while a task is running.

Press ++cmd+0++ and clear Search to export every row, or choose a kind first to export only that kind.

## Export Rename Report is unavailable

`File` → `Export Rename Report…` (++shift+cmd+e++) is available only after you have applied changes, and not while a task is running. The CSV lists applied renames only — matching what Save and Send write.

Apply first, wait for the status bar to finish, then export.

## Apply, Save, or Send is unavailable

| Reason | Apply | Save | Send |
|--------|-------|------|------|
| No document is open | Unavailable | Unavailable | Unavailable |
| A task is running (the status bar shows progress) | Unavailable | Unavailable | Unavailable |
| No selected, visible row would change | Unavailable | Unavailable unless names were applied earlier | Unavailable unless names were applied earlier |
| More than one timeline or library is open | | Unavailable | |
| Final Cut Pro is not installed | | | Unavailable |

Read the button tooltip for the exact reason. Wait for the status bar to finish if a task is running.

See also [Main Window › Apply, Save, and Send](/user-guide/main-window/#apply-save-and-send).

## Buttons greyed out while a task runs

While Opening, Applying, or Saving, the status bar shows progress. Apply, Save, Send, Clear, Clean Cache, Export Rename Report, and Export Current Names wait until the task finishes, in the footer and the menus alike.

Wait for the status bar to clear, then try again.

## Apply the Preview Too?

After an earlier Apply, if the preview shows further new names (for example after you cleared Search), Save or Send asks whether to apply that preview too.

| Choice | What happens |
|--------|--------------|
| Apply and Save / Apply and Send | Applies the waiting preview, then writes |
| Save Applied Only / Send Applied Only | Writes only what you already applied |
| Cancel | Nothing changes |

## Saving works with one timeline or library open

Save works with a single open document. With several open, `Save` is unavailable, and its tooltip reads `Saving works with one timeline or library open.`

Press `Clear`, open only the document you want to save, then Save — or use Send to Final Cut Pro, which can send several renamed documents at once.

## Choose another name or folder

**ReEntry Pro** never replaces the file or library you opened. Save refuses a destination that is, holds, or sits inside the opened document, with a message such as `Choose another name or folder. ReEntry Pro never replaces the file it opened.`

Pick a new name (suggested names add `-ReEntry Pro`) or another folder.

## Bundle save needs Final Cut XML 1.10 or newer

Saving as an `.fcpxmld` bundle requires Final Cut XML 1.10 or newer. Older exports must be saved as `.fcpxml`, or re-exported from a newer Final Cut Pro.

## The Final Cut XML structure could not be matched

Some documents open for browsing but cannot be saved safely. Save or Send fails with a message such as `The Final Cut XML structure could not be matched to its text, so it cannot be saved safely.`

**ReEntry Pro** only writes when it can match every renamed value back to the original bytes. When that match fails, it refuses rather than risk a corrupt file.

1. Do not rely on Save for that document.
2. Re-export from Final Cut Pro and open the new export.
3. Keep the logs if the problem continues.

## Save or Send failed with a disk error

If the destination cannot be written (permissions, full disk, and similar), **ReEntry Pro** shows an alert with the failure text.

1. Choose another folder or free space on the volume.
2. Confirm you are not trying to replace the opened file.
3. Open the logs if it keeps failing.

## Renamed items that haven’t been saved

Quitting, closing the main window, or Clear asks first when you have applied names or marker types that have not yet been saved or sent.

- Cancel, then Save or Send, if you want to keep the applied names.
- Quit or Clear only if you are happy to discard applied names in the open document. The original file on disk is never modified.

## Final Cut Pro is not installed

Send to Final Cut Pro needs Final Cut Pro on this Mac. If it is missing, Send stays unavailable and may alert `Final Cut Pro is not installed. Save the XML and import it on a Mac that has Final Cut Pro.`

Install Final Cut Pro, or Save the XML and import it elsewhere.

!!! info "Info"
    You can still open, rename, Apply, and Save without Final Cut Pro. Only Send stays unavailable.

## Send did not import what I expected

Send writes a renamed copy into the app cache and opens it in Final Cut Pro. Only documents that actually have renamed items are sent, so Final Cut Pro does not import an unchanged timeline again.

1. Check the New Name column shows the names you expect. Send includes the preview; after an earlier Apply it asks Apply the Preview Too? first.
2. `File` → `Show Cache` to inspect recent Send copies.
3. Avoid Clean Cache (++cmd+k++) for a short time after Send — recent Send copies are kept briefly so Final Cut Pro can finish importing.

See also [Main Window › Cache](/user-guide/main-window/#cache).

## Final Cut Pro still shows the old names

**ReEntry Pro** never changes your Final Cut Pro library. New names reach Final Cut Pro only when you import the renamed copy.

1. Save the XML and import that saved file in Final Cut Pro (`File` → `Import` → `XML…`), or use Send to Final Cut Pro. Save and Send include the New Name preview.
2. If you chose Keep Both, or used Send to Final Cut Pro as New Copy, look at the renamed copy, not the original: Final Cut Pro imports it beside the original project or event. A new copy is in the event whose name ends in the date, the time, and ReEntry Pro.
3. Check you imported the new file (its suggested name ends in -ReEntry Pro), not the original export.
4. If Save or Send asked Apply the Preview Too? and you chose Save Applied Only or Send Applied Only, the later preview was not included.

## Final Cut Pro still shows the old Camera Angle in a multicam clip

The clips inside a multicam clip's angles are Final Cut Pro's own copies of the browser clips, with Info fields of their own. Final Cut Pro copies each angle's name into their Camera Angle when it builds the multicam clip. Changing the browser clip's Camera Angle leaves those copies as they are.

1. Type `kd:camera angle in:multicam` in Search. The rows say which multicam clip and angle they belong to, such as Camera Angle · Cam 1 · Interview › A.
2. Rename those rows, then Save or Send.

!!! info "Info"
    A multicam angle's own name (A, B, C) is separate again: it is listed under Multicam and found with `kd:angle`. See also [FAQ › Multicam angle and Camera Angle](/faq/#what-is-the-difference-between-a-multicam-angle-and-camera-angle).

## Final Cut Pro shows FCPXML warnings on import

When Final Cut Pro imports the renamed file, it may list warnings about the XML. These usually come from the original timeline or library: **ReEntry Pro** changes only the names you chose and leaves every other character as Final Cut Pro wrote it.

1. In Final Cut Pro, export an FCPXML from the original library or timeline.
2. Import that export back into Final Cut Pro, without opening it in **ReEntry Pro**.
3. If the same warnings appear, they come from the original library or timeline. Fix them there, or import the renamed file and review the items Final Cut Pro mentions.
4. If the original imports with no warnings but the renamed file shows them, contact support with both files and the logs (`Help` → `Open Logs`).

## Notifications do not appear after Send

Under `Settings` → `Notifications`:

1. Confirm `Allow Notifications` is on.
2. Press `Open macOS Notification Settings` and allow notifications for **ReEntry Pro**.
3. Remember that **ReEntry Pro** may only appear in Notification Settings after the first authorisation prompt.
4. Send again.

!!! info "Info"
    The in-app [status bar](/user-guide/main-window/#status-bar-and-footer) always shows results, including failures. Notifications are only the extra banner for a successful Send.

## Cache copies and Clean Cache

`File` → `Show Cache` reveals temporary copies and Send files. `File` → `Clean Cache` (++cmd+k++) removes cache items that are not in use.

- Clean stays unavailable while a task is running.
- Open documents and recent Send copies are kept.
- At launch, items older than one day are cleared automatically.

!!! info "Info"
    Status messages may say the cache is already empty, how many items were cleaned, or how many were kept in use.
