---
title: "Settings"
icon: octicons/gear-24
---
# Settings

![Operations Settings](/assets/rp-operations-settings.png)
/// caption
Operations Settings
///

Open **ReEntry Pro › Settings…** (++cmd+,++). **ReEntry Pro** Settings has two tabs: **Operations** and **Notifications**. Each tab includes a `?` help button.

## Operations

The Operations tab lists every **saved operation** by **Name** and **Steps**. Save and Load for the live stack live in the [operations sidebar](/user-guide/operations/#saved-operations), not here. Settings is where you tidy names and remove stacks you no longer need.

### Rename

Select a row and edit the name. A name already in use is refused; the field stays open.

### Delete

Select a row and delete — you will be asked to confirm.

### Open Preference Folder

Opens **ReEntry Pro**'s support folder in Finder, where saved operations and logs are kept.

!!! info "Info"
    If the list is empty, save the current stack from the sidebar first, then rename or delete it here.

!!! info "Info"
    The preference folder is a handy place to back up your saved operations before experimenting.

## Notifications

### Allow Notifications

By <span class="md-badge">Default</span>, notifications are on.

When enabled, a macOS banner appears after a successful [Send to Final Cut Pro](/user-guide/main-window/#apply-save-and-send).

### Open macOS Notification Settings

![Notifications Settings](/assets/rp-notifications-settings.png)
/// caption
Notifications Settings
///

Select **Open macOS Notification Settings** to manage banners for **ReEntry Pro** in System Settings.

!!! info "Info"
    The in-app [status bar](/user-guide/main-window/#status-bar-and-footer) always shows results, including failures. Notifications are only the extra banner for Send. There is no switch to hide the status bar.

!!! info "Info"
    Apply, Save, Undo, and other actions stay on the status bar only — they never post a macOS notification.

!!! info "Info"
    If macOS has blocked notifications, turn them on for **ReEntry Pro** in System Settings. The status bar still shows each result.
