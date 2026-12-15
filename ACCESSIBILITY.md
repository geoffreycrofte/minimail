# Accessibility

Minimail is meant to work with a keyboard alone, with a screen reader, with speech input, and at large text sizes. This file reports where it stands against **RAWeb 1.1**, Luxembourg's web accessibility framework (EN 301 549 / WCAG 2.1, level AA), what was fixed, what is left, and how to check it yourself.

The audit was made with the [Luxembourg accessibility skillset](https://github.com/geoffreycrofte/luxembourg-accessibility-skillset) (`raweb-audit`, `raweb-code`) and the methodology behind [CheckFox](https://checkfox.eu). It is a code review with automated and scripted browser checks, **not a certified human audit**: the results below still need a screen reader pass by a person (see [How to check it](#how-to-check-it)).

## Scope

| | |
|---|---|
| Framework | RAWeb 1.1, target level AA |
| Date | 2026-12-15 |
| What | The web interface in `src/` and `index.html`, run with demo mail (`bun run demo`) |
| Screens | Inbox list (and the other mailboxes), search, a thread, writing a message, settings, keyboard shortcuts, subscriptions, the snooze menu and the command menu, light and dark |
| Not covered | The mail itself (HTML written by senders, shown in the "Original" frame), Google's sign-in pages, the Mac app's native window and menus (`desktop/`) |

## Summary

Automated check (axe-core 4, WCAG 2.1 A/AA and best practice, Chromium), demo mail:

| Screen | Before | After |
|---|---|---|
| Inbox | 3 rules, 57 contrast failures | 0 |
| Thread | 3 rules, 12 contrast failures | 0 |
| Write | 4 rules, 9 contrast failures | 0 |
| Settings | 3 rules, 17 contrast failures | 0 |
| Keyboard shortcuts | 3 rules, 5 contrast failures | 0 |

Automated tools find about a third of the problems. The criteria below were reviewed by reading the code against each RAWeb test.

Themes 1 to 13, 113 criteria:

| Verdict | Before | After |
|---|---|---|
| Conforming (C) | 39 | 57 |
| Non-conforming (NC) | 18 | 0 |
| Not applicable (NA) | 52 | 52 |
| To verify by hand | 4 | 4 |
| **Conformance rate (C / (C + NC))** | **68 %** | **100 %, pending the 4 manual checks** |

Two of the 18 failures blocked keyboard users completely. Themes 15 to 17 (20 criteria) are not applicable; theme 14 (3 criteria, documentation) was not evaluated.

## What was fixed

### Critical

**1. Tab, the arrow keys, Space and Page Down did nothing on the main screens** (RAWeb 7.3, 12.9, level A)
The shortcut handler in `src/App.tsx` looked up the pressed key among the commands. A key with no shortcut (Tab, arrows, Space, Page Down) came back as `null`, which matched the commands that have no key, like "Select all". The handler then cancelled the key and ran that command. Keyboard users could not move between buttons or scroll the page. Unmatched keys are now left to the browser.

**2. Single-key shortcuts could not be turned off** (RAWeb 12.10, level A)
`e`, `r`, `!`, `/`, `1`–`5` and the others act without a modifier. Speech input users and people who press keys by accident trigger archive or spam without meaning to. **Settings › Keyboard › Single-key shortcuts** now turns them off. Buttons, ⌘K and shortcuts with ⌘ keep working. The digits in the snooze menu stay on, because they only act while focus is in that menu.

### Major

| Criterion | Problem | Fix |
|---|---|---|
| 3.1 (A) | Unread mail was shown only by bold text and a blue dot | Each unread row now also says "Unread" to assistive technologies; selected rows say "Selected" |
| 3.2 (AA) | Secondary text (`--faint`: dates, previews, tags, inactive mailboxes, field labels, placeholders) was about 3:1 in light mode and 3.9:1 in dark | `--faint` is 5.7:1 on white and 6.5:1 on black; `--soft` was darkened to keep the hierarchy |
| 7.1 (A) | `aria-label` on plain `span` elements (unread count, "Selected") is not read reliably; the "Original" button combined `aria-pressed` with a label that changes; switches read "Load pictures On, on" | Visually hidden text instead of `aria-label` on spans; the Original/Text button is a plain button with a title; the On/Off text is hidden from assistive technologies and each switch is described by its explanation |
| 7.3 (A) | Focus was lost to the page when the focused button disappeared or was disabled (Summarize, More, Remove account) | Summarize and More stay focusable while busy; the summary takes focus when it arrives; the account removal confirmation moves focus to Keep, and back to Remove |
| 7.5 (AA) | Toasts ("Archived …", "Sending…") were added inside a new `role="status"` element, which screen readers often ignore; errors had no role; summarizing and copying were silent | One status region is always present for toasts; errors use `role="alert"`; summarizing, "Summary ready", "Copied" and "Looking through your mail…" on Subscriptions are announced |
| 8.6 (A) | Every screen was titled "Minimail" | The title names the screen: "Inbox (5 unread) – Minimail", the subject of the open thread, "Write – Minimail", "Settings – Minimail" |
| 9.1 (A) | No level 1 heading on the mailboxes or when writing; senders in a thread were not headings | A visually hidden `h1` names the mailbox ("Inbox", "Search results") or "New message"; each open message starts with an `h2` naming its sender |
| 9.2 (A) | No `main` landmark and no `search` landmark | Every screen has one `main`; the search field is in a `search` landmark |
| 10.7 (A) | Text fields had their focus outline removed; snooze choices and the active suggestion in the command menu and address fields were marked only by a 5 % tint | Fields get a 2 px outline in the caret colour; snooze choices get an outline; active options get a 2 px bar |
| 11.1 (A) | The message body and the reply had only a placeholder; the From button did not say it was the sender | The body is labelled "Message", the reply "Reply to …"; the From button is named "From john.doe, john.doe@example.com" |
| 11.5, 11.6 (A) | The account filter (All, john.doe, …) was a row of buttons with no group or label | A group with a visible "Accounts" label |
| 11.9 (A) | "Change", "Copy" and "Remove" did not say what they change, copy or remove | "Change recipients", "Copy the Claude Code command", "Remove john.doe@example.com" for assistive technologies; the visible text is unchanged |
| 11.10 (A) | Sending with a missing or wrong address showed an error but the field was not marked | The field gets `aria-invalid` and `aria-describedby` pointing at the message, and takes focus |
| 12.7 (A) | No way to skip the mailbox navigation | A "Skip to content" link appears on the first Tab and moves focus to the screen's heading |
| 12.8 (A) | Opening a thread, going back, or opening settings left focus on the page itself, so the next Tab started from the top | Focus moves to the new screen's heading, or back to the current row on the list; fields with `autofocus` keep it |

## Results by theme

C: conforming. NC: non-conforming. NA: not applicable. "Was NC" marks what this audit fixed.

### 1. Images
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 1.1 | A | C | No image conveys information: sender logos and initials repeat the sender's name next to them |
| 1.2 | A | C | Logos have `alt=""`, initials are `aria-hidden` |
| 1.3–1.9 | A/AA | NA | No informative images, CAPTCHAs, images of text or captions |

### 2. Frames
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 2.1 | A | C | The original message frame has a title |
| 2.2 | A | C | "Original message from Maya Chen" |

### 3. Colours
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 3.1 | A | C, was NC | Unread and selected are also given in text |
| 3.2 | AA | C, was NC | Smallest ratio now 4.9:1 (secondary text on a selected row, light mode) |
| 3.3 | AA | C | Unread dot 5.6:1, focus outlines use the text colour or the caret colour (5.6:1 light, 7:1 dark) |

### 4. Multimedia, 5. Tables
NA: no media and no tables.

### 6. Links
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 6.1 | A | C | Links in mail keep their text; a link whose text names another domain is followed by "(goes to …)" |
| 6.2 | A | C | |

### 7. Scripts
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 7.1 | A | C, was NC | Comboboxes (command menu, address fields) follow the ARIA pattern with `aria-activedescendant`; switches use `role="switch"` |
| 7.2 | A | NA | |
| 7.3 | A | C, was NC | Tab and scrolling keys work; focus is kept. "Mark read" has no tab stop, by design: U and ⌘K do the same |
| 7.4 | A | C | Screens change only when you act; refreshing the list keeps the current row |
| 7.5 | AA | C, was NC | |

### 8. Mandatory elements
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 8.1–8.5 | A | C | `<!doctype html>`, `lang="en"`, valid output, a title |
| 8.6 | A | C, was NC | |
| 8.7, 8.8 | AA | NA | The interface is in English only; mail in other languages is third-party content |
| 8.9 | A | C | |
| 8.10 | A | NA | |

### 9. Information structure
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 9.1 | A | C, was NC | |
| 9.2 | A | C, was NC | `banner`, `navigation` (Mailboxes), `search`, `main` |
| 9.3 | A | C | Lists of threads, accounts, setup steps; shortcuts in a `dl` |
| 9.4 | A | NA | Quoted mail is shown as the sender wrote it, as plain text |

### 10. Presentation
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 10.1–10.3 | A | C | |
| 10.4 | AA | To verify | Sizes are in px, which browsers zoom; check at 200 % |
| 10.5 | AA | C | Text and background colours are always set together |
| 10.6 | A | C | Links are underlined |
| 10.7 | A | C, was NC | |
| 10.8 | A | C | Text for assistive technologies only is hidden with `.visually-hidden`, on purpose |
| 10.9, 10.10 | A | C | |
| 10.11 | AA | To verify | There is a layout below 640 px; check at 320 px wide |
| 10.12 | AA | To verify | Rows cut long subjects with an ellipsis; the full text is in the thread |
| 10.13 | AA | NA | Only native `title` tooltips |
| 10.14 | A | NA | |

### 11. Forms
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 11.1 | A | C, was NC | |
| 11.2–11.4 | A/AA | C | |
| 11.5, 11.6 | A | C, was NC | Account filter group, with a visible label |
| 11.7 | A | C | |
| 11.8 | A | NA | No `select` |
| 11.9 | A | C, was NC | |
| 11.10 | A | C, was NC | Applies to writing and replying |
| 11.11 | AA | C | Errors say what to do: "Add someone to send this to." |
| 11.12 | AA | C | Ten seconds to undo a send; account removal asks first |
| 11.13 | AA | NA | No field asks for the user's own personal data |

### 12. Navigation
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 12.1 | AA | C | Mailbox navigation, search and the command menu |
| 12.2 | AA | C | |
| 12.3, 12.4 | AA | NA | A single screen app, no site map |
| 12.5 | AA | C | Search is always in the same place, and on `/` |
| 12.6 | A | C | Landmarks and headings |
| 12.7 | A | C, was NC | |
| 12.8 | A | C, was NC | |
| 12.9 | A | C, was NC | |
| 12.10 | A | C, was NC | |
| 12.11 | A | C | Menus that open (snooze, commands) take focus |

### 13. Consultation
| Criterion | Level | Verdict | Notes |
|---|---|---|---|
| 13.1 | A | To verify | The list refreshes every 30 s by script, which RAWeb's tests do not cover; toasts disappear after 6 s but stay while hovered or focused |
| 13.2 | A | C | New windows open only from a link you activate |
| 13.3–13.6 | A | NA | |
| 13.7, 13.8 | A | C | No flashing; the only motion is an 80 ms row tint, off with reduced motion |
| 13.9 | AA | C | |
| 13.10, 13.12–13.14 | A/AA | NA | |
| 13.11 | A | C | Actions run on click release |

### 14–17. EN 301 549 themes
Theme 14 (documentation and accessibility features) was not evaluated; this file is a start. Minimail has no editing tool for others' content, no support service and no real-time communication: themes 15–17 are NA.

## What is left

1. **The keyboard cursor (J, K) is marked by a 5 % tint**, and only on devices with a mouse. It is not DOM focus, so it is not a 10.7 failure, but people with low vision cannot see it. A bar in the caret colour, like the active option in menus, would fix it.
2. **Toasts with Undo leave after 6 seconds.** They stay while hovered or focused, and Z undoes the last change at any time, but a setting for a longer delay would help people who read slowly.
3. **Mail written in HTML** (the "Original" view) is as accessible as its sender made it. The plain text view is the default.
4. **The Mac app** (`desktop/`): its window, menus and Dock behaviour were not audited.
5. The four criteria marked "To verify" need a person and a browser.

## How to check it

Start the demo: `bun install`, then `bun run demo`, and open http://localhost:8787.

1. **Keyboard only.** Press Tab: "Skip to content" appears top left. Enter moves focus to the "Inbox" heading. Tab goes through the mailboxes, Search, Write, Settings, the account filter and every row. Every focused element has a visible outline, including text fields.
2. **Scrolling.** On the inbox, Space and Page Down scroll the list; the arrow keys too.
3. **Focus between screens.** Open a thread with Enter: focus is on its subject and the tab title is the subject. Press Esc: focus is back on that row. Press C: focus is in To.
4. **Single-key shortcuts.** In Settings › Keyboard, turn "Single-key shortcuts" off. Back on the inbox, E, C and / do nothing; ⌘K still opens the command menu, which runs everything. Turn it back on.
5. **Errors.** Press C, then Send with nothing filled in: "Add someone to send this to." is read out, and focus goes to To. With VoiceOver, To is announced as invalid, followed by the message.
6. **Screen reader** (VoiceOver: ⌘F5 on macOS). On the inbox, rows read "Unread, Ledgerline, Your payout…". Archive a thread with E: "Archived …" is read out. In a thread, the rotor's headings list has the subject and each sender. Press Summarize: "Summarizing…", then the summary is read.
7. **Contrast.** In light and dark mode, dates, previews and inactive mailbox names are readable; check them with a contrast tool if in doubt (at least 4.5:1).
8. **Zoom and reflow.** Zoom to 200 %, then make the window 320 px wide: nothing is cut off or overlaps, and there is no horizontal scrolling.
9. **Automated.** With the axe DevTools extension, each screen reports no violations.

Found a barrier? Open an issue and say which screen, what you used (keyboard, screen reader and version, zoom), and what happened.
