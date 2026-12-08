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

See also [Open Preference Folder](/user-guide/settings/#open-preference-folder).

## Drop a Final Cut Pro XML file or library

**ReEntry Pro** expects a timeline or library export — a `.fcpxml` / `.fcpxmld` file, or a timeline or library dragged from Final Cut Pro.

You will see an alert such as `Drop a Final Cut Pro XML file or library export.` or `Drop a timeline or library from Final Cut Pro, or an .fcpxml / .fcpxmld file.` when the drop or pasteboard has nothing usable.

1. Export XML from Final Cut Pro, or drag a **timeline** or **library** from Final Cut Pro onto the window.
2. Or use File › Open XML… (++cmd+o++) / **Choose File** on the drop zone.

See also [Main Window › Opening a document](/user-guide/main-window/#opening-a-document).

## This file could not be opened

If a file cannot be read as Final Cut Pro XML, **ReEntry Pro** shows an alert naming the file and reason. The status bar uses a failure tone.

1. Re-export the timeline or library from Final Cut Pro.
2. Confirm the file is not truncated or a non-XML document.
3. Open the logs (`Help` → `Open Logs`) if it keeps failing.

!!! info "Info"
    When several files are opened together and some fail, successful documents stay open. The alert lists each failed file. The status bar may read `Opened N items · M file(s) could not be opened`.

## Hidden markers are missing from the list

Final Cut Pro exports markers that sit outside the used part of a clip. Those markers are hidden in the timeline. **ReEntry Pro** leaves them out of the list, kind counts, numbering, and renames unless Search includes `st:hidden`.

The open status may mention how many hidden marker rows were left out.

Type `st:hidden` in Search when you need to see or rename them.

See also [Search › Status](/user-guide/search/#status-values) and [Main Window › Hidden markers](/user-guide/main-window/#hidden-markers).

## No matching items / nothing to show

The list shows **No matching items** or the status bar says **Nothing to show** when Search or the kind filter hides every row. **No item types selected** means the filter has no kinds ticked.

1. Clear the search field.
2. Press ++cmd+0++ for **All Items**, or choose the kind you need (++cmd+1++–++cmd+9++).

See also [Search](/user-guide/search) and [Kind filter](/user-guide/main-window/#kind-filter).

## The Final Cut XML structure could not be matched

Some documents open for browsing but cannot be saved safely. Save or Send fails with a message such as `The Final Cut XML structure could not be matched to its text, so it cannot be saved safely.`

**ReEntry Pro** only writes when it can match every renamed value back to the original bytes. When that match fails, it refuses rather than risk a corrupt file.

1. Do not rely on Save for that document.
2. Re-export from Final Cut Pro and open the new export.
3. Keep the logs if the problem continues.

## Caption has mixed styling / text could not be matched

Captions with mixed styling, or captions whose on-screen text **ReEntry Pro** cannot safely locate in the file, stay **locked**. They appear as problems when a card would change them.

1. Leave those captions alone, or rebuild them as plain text in Final Cut Pro and re-export.
2. Deselect them before Apply if the rest of the stack is ready.

!!! info "Info"
    Operations cannot flatten mixed caption styling.

See also [Main Window › Captions](/user-guide/main-window/#captions).

## Caption needs several lines

A multi-block caption must keep one line per text block. The problems sheet may say `Caption needs N lines, one per text block`.

Use an [operation](/user-guide/operations) that keeps the same number of lines, or hand rename with one typed line per block (Option-Return for a new line). Empty lines are refused.

## Empty Metadata fields are missing from the list

Empty Info fields (Reel, Scene, Take, and so on) stay out of the list unless Search includes `st:empty`.

1. Press ++cmd+9++ for **Metadata**, or use All Items.
2. Type `st:empty` (optionally with `kd:reel`, `kd:scene`, and so on).

See also [Main Window › Metadata](/user-guide/main-window/#metadata).

## Name cannot be empty / contains invalid characters

If a preview would leave a name blank, or includes illegal control characters, that row is listed as a problem and skipped by Apply. Other selected rows still rename.

Adjust the stack so names are not empty, or deselect the problem rows.

## Invalid regular expression

A [Regular Expression](/user-guide/operations/regular-expression) card with a bad pattern marks affected rows with `Invalid regular expression` and stops for those rows.

Fix the pattern, turn the card off, or deselect those rows. Use [Find & Replace](/user-guide/operations/find-replace) when you do not need a regular expression.

## A Metadata Tag has no value for this row

Under New Name you may see a grey note such as **No Project**, **No Clip Name**, or **No Timecode**. That card left the name alone rather than writing half a name.

1. Remove or change the tag, or use tags that exist for that kind of row.
2. Or accept the pass-through — it is not a blocking problem.

See also [Metadata Tags › Missing tags](/user-guide/metadata-tags/#missing-tags).

## Same name as other projects or clips

When the preview would give a project the same name as another project in its event, or a compound / multicam clip the same name as another of its kind, changing rows show Final Cut's duplicate stripes and a **Same name as N others** note. Search `st:duplicate` lists them.

This is a **warning only**. Apply still works — Final Cut Pro allows duplicate names. Change the preview if you want unique names.

See also [Main Window › Duplicate names](/user-guide/main-window/#duplicate-names).

## Marker type could not be matched to the file

A [Marker Type](/user-guide/operations/marker-type) card can only retarget markers Final Cut wrote as self-closing tags. Markers that cannot be matched safely stay as a problem: `Marker type could not be matched to the file`.

Skip those markers, or change type only on ordinary Standard / To Do / Completed / Chapter markers.

## Selected items will not be renamed

The status bar problems count opens a sheet listing selected rows that will not rename (locked captions, empty names, invalid patterns, and similar).

When Apply, Save, or Send would rename some rows and skip others, **ReEntry Pro** may ask **Proceed with Warnings?**

- Fix or deselect the problem rows, then try again.
- Or proceed to rename the rows that can change. The status bar reports how many were applied and how many were skipped.

## Apply, Save, or Send is unavailable

Buttons and menus stay disabled when:

- No document is open
- No selected, visible rows would change
- A task is already running (status bar shows progress)
- **Save** — more than one timeline or library is open
- **Send** — Final Cut Pro is not installed
- **Send** — nothing has been renamed yet

Read the button tooltip for the exact reason. Wait for the status bar to finish if a task is running.

See also [Apply, Save, and Send](/user-guide/main-window/#apply-save-and-send).

## No Changes to Save

You may see `The current operation would not change any selected names.` when Apply has nothing to do.

1. Confirm the right rows are selected and visible (kind filter and [Search](/user-guide/search)).
2. Check that cards are on, and that [Applies to](/user-guide/operations/#applies-to) includes those kinds.
3. Adjust the stack until New Name differs from Current Name.

## Saving works with one timeline or library open

**Save** works with a single open document. With several open, **ReEntry Pro** asks you to clear the others first.

Clear extra documents, then Save — or use **Send to Final Cut Pro**, which can send several renamed documents at once.

## Apply the Preview Too?

After an earlier Apply, if the preview shows further new names (for example after you cleared Search), Save or Send asks whether to apply that preview too.

- **Apply and Save** / **Apply and Send** — commit the pending preview, then write
- **Save Applied Only** / **Send Applied Only** — write only what you already applied
- **Cancel** — stay as you are

## Choose another name or folder

**ReEntry Pro** never replaces the file or library you opened. Save refuses a destination that is, holds, or sits inside the opened document, with a message such as `Choose another name or folder. ReEntry Pro never replaces the file it opened.`

Pick a new name (suggested names add `-ReEntry Pro`) or another folder.

## Bundle save needs Final Cut XML 1.10 or newer

Saving as an `.fcpxmld` bundle requires Final Cut XML **1.10** or newer. Older exports must be saved as `.fcpxml`, or re-exported from a newer Final Cut Pro.

## Final Cut Pro is not installed

**Send to Final Cut Pro** needs Final Cut Pro on this Mac. If it is missing, Send stays unavailable and may alert `Final Cut Pro is not installed. Save the XML and import it on a Mac that has Final Cut Pro.`

Install Final Cut Pro, or **Save** the XML and import it elsewhere.

!!! info "Info"
    You can still open, rename, Apply, and Save without Final Cut Pro. Only Send stays unavailable.

## Send did not import what I expected

Send writes a renamed copy into the app cache and opens it in Final Cut Pro. Only documents that actually have renamed items are sent, so Final Cut Pro does not import an unchanged timeline again.

1. Confirm you Applied names before Send.
2. File › Show Cache to inspect recent Send copies.
3. Avoid **Clean Cache** (++cmd+k++) for a short time after Send — recent Send copies are kept briefly so Final Cut Pro can finish importing.

See also [Main Window › Cache](/user-guide/main-window/#cache).

## Renamed items that haven’t been saved

Quitting, closing the main window, or **Clear** asks first when you have applied names or marker types that have not yet been saved or sent.

- Cancel, then **Save** or **Send**, if you want to keep the applied names.
- Quit or Clear only if you are happy to discard applied names in the open document. The original file on disk is never modified.

## Notifications do not appear after Send

1. Open Settings › [Notifications](/user-guide/settings/#notifications) and confirm **Allow Notifications** is on.
2. Press **Open macOS Notification Settings** and allow banners for **ReEntry Pro**.
3. Send again.

!!! info "Info"
    The in-app [status bar](/user-guide/main-window/#status-bar-and-footer) always shows results, including failures. Notifications are only the extra banner for a successful Send.

!!! info "Info"
    **ReEntry Pro** only appears in macOS Notification Settings after the first authorisation prompt.

## Cache copies and Clean Cache

File › Show Cache reveals temporary copies and Send files. File › Clean Cache (++cmd+k++) removes cache items that are not in use.

- Clean stays unavailable while a task is running.
- Open documents and recent Send copies are kept.
- At launch, items older than one day are cleared automatically.

!!! info "Info"
    Status messages may say the cache is already empty, how many items were cleaned, or how many were kept in use.

## Saved operations, Load, and the preference folder

- Saving a stack with a name that already exists asks before replacing.
- Load with unsaved card changes asks before replacing the live stack.
- Renaming in Settings refuses a name already in use.
- Delete in Settings asks for confirmation; the live sidebar stack is unchanged.

Use **Open Preference Folder** (from Load, or from Settings › Operations) to back up `operations.json` before experimenting.

See also [Operations › Saved operations](/user-guide/operations/#saved-operations) and [Settings › Operations](/user-guide/settings/#operations).

## Cannot rename a row by hand

Hand rename (double-click or **Rename…**) fails when:

- The row is hidden by the kind filter or Search
- The caption is locked
- A multi-line caption has the wrong number of lines, or an empty line
- The typed name is empty or invalid

Clear filter/search, fix the typed lines (Option-Return between caption blocks), or use an operation for locked captions.

See also [Main Window › Rename by hand](/user-guide/main-window/#rename-by-hand).

## Export Rename Report is unavailable

File › Export Rename Report… (++shift+cmd+e++) is available only after you have applied changes. The CSV lists applied renames only — matching what Save and Send write.

Apply first, then export.

## From List left a row unchanged

A [From List](/user-guide/operations/from-list) card leaves a row alone when:

- The list has no matching entry (In Order past the end shows **No list entry**)
- A Pairs old name does not match the name as earlier cards left it
- An Exported Current Names line no longer matches the row's ID and current name
- The new name is blank or the same as the current name

Check the card's status line. For exported lists, edit only **New Name** in the spreadsheet — see [Export Current Names](/user-guide/main-window/#export-current-names).

## An operation didn’t change this row

A card leaves a row alone when:

- The card is **off**
- [Applies to](/user-guide/operations/#applies-to) excludes that kind
- [Only when](/user-guide/operations/#only-when) does not match the row (tested on Current Name, before the stack runs)
- The row is not selected, or is hidden by the kind filter or Search
- A Metadata Tag had no value (see above)

Turn the card on, widen Applies to / Only when / filter / search, and check selection.

## Search and Only when seem to do the same thing

They share short codes, but they are not interchangeable.

| Symptom | Likely cause |
|---------|----------------|
| Other rows vanished from the list | You typed the code in **Search**, not Only when |
| Other cards also stopped renaming those rows | Search hides them from the whole stack |
| One card skipped rows but the list still shows them | That card’s **Only when** did not match (or Applies to excluded the kind) |
| A saved operation “forgot” the filter | Search is never saved; put the filter in **Only when** on the card |

Remember: Only when is tested on the **Current Name** before the stack runs — not on the New Name preview. A Find & Replace that changes `TEMP` to `FINAL` does not make a later Only when `nm:FINAL` match that row in the same Apply.

See also [Operations › Only when](/user-guide/operations/#only-when) and [FAQ › Search vs Only when](/faq/#what-is-the-difference-between-search-and-only-when).

## Only when matched the wrong rows / no rows

1. Confirm the query uses the same short codes as [Search](/user-guide/search) (`mk:todo`, `sc:*`, `nm:temp|tmp`, and so on).
2. Remember Only when sees the name **before** earlier cards run — write the condition against Current Name.
3. Empty Only when means every row the card already reaches (after Applies to, selection, and Search).
4. Press the `i` button beside Only when for the in-app cheat sheet.

## Applies to left clips alone (or markers alone)

Applies to only narrows kinds for **that card**. If you ticked Marker Names, clips pass through unchanged. Marker Type has no Applies to — use Only when (`mk:chapter`) or Search / the kind filter instead.

Number Sequence and From List (In Order) number or list only the rows they apply to, so a narrow Applies to also changes how many numbers are consumed.

## Number Sequence skipped numbers / restarted oddly

1. Check **Applies to** and **Only when** — skipped kinds and non-matching rows do not consume a number.
2. Check Search and the kind filter — hidden rows are not numbered.
3. With **Restart for each project** on, each project starts again from Start.
4. File Order vs Timeline Order changes which row gets which number when play order differs from list order.

See also [Number Sequence](/user-guide/operations/number-sequence).

## I put mk:chapter in Search but other cards still need those rows

Search hides non-matching rows from **every** card. Clear Search (or widen it), then put `mk:chapter` in **Only when** on the card that should be chapter-only. Leave Only when empty on cards that should still touch every selected row.

## Only when used New Name from a card above

It does not. Only when always tests the **Current Name** (and the row’s other fields) as they are before the stack runs. If Find & Replace turns `TEMP` into `FINAL`, a later Only when `nm:FINAL` still fails for that row in the same Apply. Put the condition on the original text, or Apply first, then run a second stack against the new Current Names.

## Empty Metadata / hidden markers never appear for Only when

`st:empty` and `st:hidden` rows stay out of the list unless Search includes those codes. Type `st:empty` or `st:hidden` in Search first so the rows exist to select, then set Only when (for example `kd:reel st:empty`) on the card.

## Saved operation ignored my Search filter

Search is never stored with a saved operation. Put lasting filters in each card’s **Only when** (and **Applies to**), then Save the stack again.

## Undo does not undo what I expected

Outside a text field, ++cmd+z++ / ++shift+cmd+z++ undo and redo Apply batches (up to 100 each).

While a text field is focused (search, an operation field, Settings, Save Operation), those shortcuts undo and redo **typing** only — they never fall back to a rename.

See also [Keyboard Shortcuts › Edit](/user-guide/keyboard-shortcuts/#edit).

## Save or Send failed with a disk error

If the destination cannot be written (permissions, full disk, and similar), **ReEntry Pro** shows an alert with the failure text.

1. Choose another folder or free space on the volume.
2. Confirm you are not trying to replace the opened file.
3. Open the logs if it keeps failing.

## Buttons greyed out while a task runs

While Opening, Applying, or Saving, the status bar shows progress. Apply, Save, Send, Clear, and Clean Cache wait until the task finishes.

Wait for the status bar to clear, then try again.
