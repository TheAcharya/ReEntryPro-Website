---
title: "Settings"
icon: octicons/gear-24
---
# Settings

![Operations Settings](/assets/rp-operations-settings.png)
/// caption
Operations Settings
///

Open `ReEntry Pro` → `Settings…` (++cmd+,++). **ReEntry Pro** Settings has two tabs: Operations and Notifications. Each tab includes a `?` help button.

## Operations

The Operations tab lists every saved operation by Name and Steps. Save and Load for the live stack live in the [operations sidebar](/user-guide/operations/#saved-operations), not here. Settings is where you tidy names and remove stacks you no longer need.

### Rename

Select a row, then press the pencil button under the table. Type the new name and press ++return++, or press the button again (it shows a tick). A name already in use is refused, and you are asked to choose a different one.

### Delete

Select a row, then press the − button under the table, and confirm. The operation is removed from Load; the stack in the sidebar stays as it is.

### Open Preference Folder

Opens **ReEntry Pro**'s support folder in Finder, where saved operations and logs are kept.

!!! info "Info"
    If the list is empty, save the current stack from the sidebar first, then rename or delete it here.

!!! info "Info"
    The preference folder is a handy place to back up your saved operations before experimenting.

## Notifications

![Notifications Settings](/assets/rp-notifications-settings.png)
/// caption
Notifications Settings
///

### Allow Notifications

By <span class="md-badge">Default</span>, notifications are on.

When enabled, a macOS banner appears after a successful [Send to Final Cut Pro](/user-guide/main-window/#apply-save-and-send).

### Open macOS Notification Settings

![macOS Notification Settings](/assets/rp-general-settings-notifications_macOS.png)
/// caption
macOS Notification Settings
///

Select the `Open macOS Notification Settings` button to open macOS Notification Settings. Navigate to **ReEntry Pro** to manage notification settings.

!!! info "Info"
    If macOS has blocked notifications, turn them on for **ReEntry Pro** in System Settings. **ReEntry Pro** appears there after you allow notifications the first time.

!!! info "Info"
    The [status bar](/user-guide/main-window/#status-bar-and-footer) always shows every result, including failures, and there is no switch to hide it. Send is the only action that also posts a macOS notification; Apply, Save, Undo, and the rest stay on the status bar.
