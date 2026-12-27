---
name: raycast-ux-feedback
description: UX policy for the Raycast extension in `raycast/src/`. Every action gives feedback and has a keyboard shortcut. Read it before you add, change, or review an `Action`, a `List`, a `Form`, a `Detail`, or a command.
---

# Raycast feedback and shortcuts

Raycast has no status bar that an extension can change.
Toasts and HUDs tell the user what happened, and shortcuts show what the user can do.

## Feedback

- **Long work:** show an `Animated` toast, and change the same toast to `Success` when the work ends.
- **Error:** hide the animated toast, then call `showFailureToast(error, { title })` from `@raycast/utils`.
- **The view closes:** use `showHUD`, because a toast belongs to the open window.
- **`no-view` command:** use `showHUD` with details, such as the profile ID and the flag count. `showFailureToast` is fine for errors, because Raycast shows a toast as a HUD when the window is closed.
- **Bulk or destructive work:** ask with `confirmAlert` and `Alert.ActionStyle.Destructive` first. Then report amounts, such as the number of profiles and the freed size.
- **Nothing to do:** use a `Failure` toast, so that it does not look like a success.

## Shortcuts

Return runs the first action of an `ActionPanel`. Every other action needs a `shortcut`.
Use `Keyboard.Shortcut.Common.*` when one fits, because `@raycast/prefer-common-shortcut` warns about a copy of its keys.
These are the project conventions for the rest:

| Intent | Shortcut |
|--------|----------|
| Second primary action, or edit | ⌘⏎ |
| Back to the root list | ⌘[ |
| Delete one item | ⌃X |
| Delete all, or clear | ⇧⌘⌫ |
| Reset a form | ⇧⌘R |
| Tool action | ⇧⌘ and a letter |
| Open a subview from the root list | ⌘ and the first letter of its name |

- Do not use ⌘K or ⌘P. Raycast reserves them.
- Do not use one shortcut twice in an `ActionPanel`, because only one of the actions gets it.
- Show the shortcut of a root list item with `accessories={[{ tag: "⌘L" }]}`, because Raycast does not show it in the row.

## Views

- Set `navigationTitle` on every `List`, `Form`, and `Detail`.
- Use `searchBarPlaceholder` as a status line with counts and totals.
- Give every action an `icon`, and give every delete action `Action.Style.Destructive`.

Examples: `handleDeleteAll` in `raycast/src/profiles/ProfileList.tsx`, and `launchWithValues` in `raycast/src/launch.ts`.
