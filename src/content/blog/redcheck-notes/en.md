---
title: "Markdown without Markdown"
description: "A user asked for free notes in RedCheck. A plain textarea shipped first; then Markdown, with an editor built for people who have never written a line of it, and checklists you can tick while reading."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 21
  arc: "Working with Agents"
topics: [frontend, backend]
---

In September, a RedCheck user sent a suggestion through the feedback
form in Settings: a place to write free notes, "so it feels even more
like a planner". Their example was exactly the kind of thing that
doesn't fit anywhere else: "this weekend's priorities are Algebra III
and Stochastics".

![The suggestion in RedCheck's developer dashboard, in Spanish: a section for notes, "para que fuese aún más como una agenda", with the example about this weekend's priorities and the idea of an icon under the heatmap. Below it, the status buttons, an internal note box and a reply ready to send.](./feedback.webp "The original suggestion, as it reached my feedback inbox. The author's email is blurred.")

They were right that it had no home. Tasks have deadlines and subjects.
Events have dates. Nothing in RedCheck held plain text. In my paper
planner, the margins did that job.

## The boring version first

The backend half was deliberately small. A `Note` belongs to a user and
has content, up to 5,000 characters, and two timestamps. No subject, no
date, no soft delete. Four endpoints (list, create, update, delete),
all scoped to the current user, and one user can never read or touch
another user's note. I used the calendar events as the template for
every layer, so there was nothing new to review except the domain.

The frontend half was a modal with a list and a textarea, opened from a
"Notes" button under the activity heatmap, where the user who suggested
it had asked for it. It shipped the same day, and it worked.

Then I used it. A note with priorities wants a checklist. A note with
three sections wants headings. Plain text was fine for one line and
clumsy for anything else.

## The obvious answer, and its problem

The obvious answer is Markdown. It's plain text, so the backend doesn't
change at all. It's what every developer already writes. And old notes,
written as plain text, are already valid Markdown.

The problem is the user. Most people who plan their week in RedCheck
have never typed `- [ ]` in their life, and shouldn't need to. If the
editor expects them to know the syntax, formatting is a feature only I
can use.

So the requirement became: notes are Markdown, and writing them doesn't
require knowing Markdown.

## An editor that writes the syntax for you

![RedCheck's note editor in light mode: Write and Preview tabs, a 220/5000 counter and a "?" button, a toolbar with bold, italic, heading, lists, checklist, link, quote, code and table, and a note in Markdown below.](./note-editor.webp "The editor. The toolbar writes the syntax; you don't have to.")

- **A toolbar.** Bold, italic, heading, bulleted and numbered lists,
  checklist, link, quote, inline code and table. Each button wraps the
  selection, or applies to the current line for block formats, or
  inserts the syntax with the cursor in the right place when nothing is
  selected. Pressing it again on formatted text removes the format, so
  it behaves like a word processor's toggle.
- **Shortcuts** for the three most common ones; Ctrl or Cmd with B, I
  and K.
- **Lists that continue.** Press Enter inside a list item and the next
  one starts by itself; numbered lists count up, and new checklist
  items start unticked. Press Enter on an empty item and the list ends.
  This one matters more than the toolbar. It's what makes a list feel
  like a list instead of a syntax.
- **A preview tab** that shows the note exactly as it will look.
- **A cheat sheet** behind a "?" button; eight lines, syntax on the
  left, result on the right. It closes with a second click or Escape,
  and Escape there doesn't close the whole modal.

The undo stack was a small fight. Replacing a textarea's value from
JavaScript wipes the browser's undo history, so Ctrl+Z after a toolbar
click would do nothing. The editor inserts text through
`document.execCommand("insertText")`, which the browser records as
typing, with a fallback for browsers that don't support it.

All the text logic lives in pure functions; applying a format to a
selection, continuing a list, toggling a checkbox on a given line, and
getting a note's first line without its syntax for the list. They're
the most tested part of the feature, because they're where the edge
cases live (a selection across several lines, a heading toggled off, a
numbered list at item 9).

## Reading is the point

Most of the time, a note is read, not written. Opening one now shows it
rendered, with Edit and Delete next to it.

![A rendered note in dark mode titled "Weekend priorities", with a bold word, a checklist with one item ticked in red and two unticked, and a quote at the bottom.](./note-rendered.webp "A note as you read it. The checkboxes work.")

The checklists are real checkboxes. Ticking one while reading flips
that single line's `[ ]` to `[x]` in the text and saves the note at
once, without opening the editor. If the save fails, the tick goes back
and an error toast says so. The line comes from the Markdown parser's
source positions, so ticking the third item never touches the first.

That's the moment the feature stopped being "Markdown support" and
became a planner page. Write the weekend's priorities on Friday, tick
them off on Sunday.

## What a note can't do

A note is something a user writes and later reads, and that is all it
should be able to do. Rendering user content is where that's easy to
get wrong.

- **No raw HTML.** HTML inside a note is shown as text, never run.
- **No dangerous links.** Links open in a new tab with
  `noopener noreferrer`, and `javascript:` URLs are dropped.
- **No images.** An image in a note shows its alt text instead of
  loading. A note can't pull in outside content, or tell a server that
  someone opened it.

The Markdown libraries only load with the notes modal, which was
already lazy, so none of this weighs on the dashboard's first load.

## Two writers, one note

A few days later notes got a second writer; AI assistants, through
RedCheck's MCP server ([part 23](/blog/redcheck-mcp/)). That raised a
question the textarea never had to answer. What happens if Claude
updates a note while you're editing the same one in the app?

The API has no versioning, so the MCP tool for updating a note requires
the `updatedAt` it read, and refuses if the note changed in between.
The assistant has to read it again instead of overwriting your edit.

## What I took away

- Ship the boring version first. The textarea told me what the real
  feature was.
- A format is only a feature if your users can use it. The toolbar and
  list continuation are what make Markdown usable for someone who's
  never heard of it.
- Make reading interactive where it matters. Ticking a checklist
  without opening an editor is what turned notes into a planner page.
- Rendering user text is a security decision. Decide what a note can't
  do before deciding how it looks.

Thanks to the user who asked for this. If you have the next idea,
the feedback form in Settings is still the fastest way to reach me.
