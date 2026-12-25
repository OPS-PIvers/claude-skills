---
name: deslop-ui
description: "Paul's rules for interfaces that don't look machine-generated. Apply silently whenever building, restyling or changing a page, component, form, table, chart, dashboard or HTML artifact. Also use to clean up an existing screen, when the user says deslop or de-slop about an interface, says a screen looks like AI made it or like a v0 or Lovable app, or calls it cluttered, busy or generic. For prose use deslop. For the wording of on-screen strings use ui-copy."
---

# Deslop UI

Generated screens fail in one main way. Nobody ranked anything, so every box, number and button carries the same weight and the user has to do the sorting. Decide what the screen is for, make that obvious, and remove whatever doesn't serve it.

Most slop is something added, so the usual fix is to delete it. Replace it only when it was carrying meaning.

## Two ways to run

**While building.** Follow the rules as you work, then run the check at the end before Paul sees the screen. Fix what it finds. No report.

**Cleaning up an existing screen.**

1. Read the source, and render the screen when you can. Class names show what was written. A screenshot shows what shipped.
2. List what must survive: every control and what it does, the real data, the states, and the accessibility support.
3. Fix the clear violations without asking.
4. Ask with AskUserQuestion before a change to how the screen is used, such as reordering it, removing a section or moving a control somewhere else. Offer two or three concrete layouts. Ask once per pattern, not once per instance.
5. Check the result against the list from step 2, then report the changes in a few lines, along with any missing states you found.

## What outranks these rules

- **The project's own design rules.** Look for a `DESIGN.md`, a theme or token file, and design notes in `CLAUDE.md`. Where they disagree with this skill, they win. For Orono work with no rules of its own, use `ops-brand-guidelines` for colors and type.
- **Approved exceptions.** When Paul approves something this skill bans, record that exact case in the project's `DESIGN.md`, or its `CLAUDE.md` if there is no `DESIGN.md`. It doesn't extend to similar cases.
- **Behavior.** A visual cleanup never changes what a control does. If the fix needs a behavior change, report it and leave it.
- **Accessibility.** Contrast, focus rings, labels and keyboard use stay the same or get better.
- **Real content.** Never invent features, numbers, testimonials or sample people to fill a space.

## Grouping

- Group with spacing and headings first. Related things sit close together and separate groups sit further apart. The same gap everywhere groups nothing.
- A card is for a separate object the user can open, move or select. A section of a page is not a card.
- No card inside a card.
- No colored stripe on a card's edge, and no glow or colored ring as decoration. If the stripe meant something, say it in words.
- Don't stack a border, a shadow and a large corner radius on every container. Pick one treatment for the whole app.
- Lists of similar records are tables or plain rows, not a stack of cards with arrows.

## Color and finish

- The screen is neutral. The brand color marks the main action and whatever is selected.
- Red, amber and green show status only, always with a word or an icon beside them.
- Use the project's tokens. If it has none, say so. Don't invent a palette.
- Never reach for either generator palette:
  - Purple, indigo and pink gradients, gradient headline text, frosted glass panels, blurred color blobs.
  - Cream or parchment pages with terracotta, clay, mustard or tan accents. This is Claude's own habit, so check for it.
- No emoji as icons. Keep an icon only when it helps someone tell two things apart.
- No theme switch unless someone asked for one and both themes are designed.

## Numbers and charts

- Keep a number only when someone acts on it, and put it next to that action. A row of big stat tiles usually shows what was easy to count.
- A chart needs a real comparison or trend. One value is written as a number.
- No activity feed as filler.

## Controls

- One primary button per view. A delete button never looks like a save button.
- Icon-only buttons need an accessible name and a tooltip. Prefer a visible label.
- **Dialogs** are for deleting, or for a task that needs full focus. Edit a single field in place.
- **Toasts** are for a result the user can't see on screen, or to offer Undo. A change that is already visible needs no toast.
- **Skeletons** are for a real wait of about half a second or more, and match the layout that replaces them.
- No search box, filter, sort or pager that does nothing, or that a short list doesn't need.

## AI features

Name the result: "Generate questions". No sparkles, wands or stars. Say "AI" once, where the reader needs to know.

## Text

- Follow `ui-copy` for every string.
- When a control needs explaining, try a clearer label first. If it still needs help, use a tooltip that works by keyboard and touch.
- Text stays visible on the page for errors, and for side effects the user must know before acting.

## Motion

- Movement shows that something opened, moved or changed. Keep it short, and respect reduced-motion settings.
- Nothing animates on page load or scroll. No zoom on hover. No confetti or praise.
- For the details, use `animate`.

## States and real data

- A new screen ships with its empty, loading, error and no-results states.
- On an existing screen, list the missing states and offer to add them. Don't add them unasked.
- Try long names, zero items and a full class or more. Use `break-ui` for a thorough pass.

## By screen type

Work out who uses the screen and how often before judging how full it should be.

**Teacher work screens.** Opened many times a day, often mid-class.
- Compact rows, the full width of the display, and as much useful data as possible without scrolling.
- The work starts at the top. No hero, welcome banner, feature trio or slogan.
- The page title is a label, not a headline.
- No breadcrumbs when the app is only two levels deep.

**Student screens on a Chromebook.** Used by someone who should be thinking about the work.
- One task at a time, with the next step obvious.
- Larger text and buttons than a teacher screen.
- Check it at 1366 by 768 with the browser's own bars showing. The task and its main button should both be visible.

**Boards projected to a class.** Read from the back of the room.
- Fill the display. Text is very large, with strong contrast.
- Nothing depends on hover.
- Teacher controls stay quiet until needed, but are still easy to find and reach by touch.
- Never show private student information on a projected screen.

A public page, such as a landing page, can have a headline, larger spacing and more personality. The palette, invented content and accessibility rules still apply.

## Check before showing Paul

1. Can you say what this screen is for, and is that the first thing you see?
2. Does anything carry more visual weight than it deserves, or is everything the same weight?
3. Which borders, boxes, icons, numbers and sentences could go without anyone missing them? Remove them.
4. Did a value come from a framework default or a habit, not a decision?
5. Do the same things look and behave the same on sibling screens?
6. Does it hold up with real data and at the size it will be used?
7. Did a fix cause a new problem? The common one is a gradient swapped for a flat color that fails contrast.
8. Do all the controls still work, by mouse, keyboard and touch?
