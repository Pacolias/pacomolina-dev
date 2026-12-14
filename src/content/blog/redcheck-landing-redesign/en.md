---
title: "The red pen"
description: "RedCheck's landing looked like every AI startup. A written design direction, mostly a list of things to never do, a rebuild around one hand-drawn mark, and the same rules applied to the copy and enforced on the agents that write it."
date: 2026-12-13
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 24
  arc: "Working with Agents"
topics: [frontend, ai]
---

Back in [part 12](/blog/redcheck-landing/), RedCheck got a front door.
It worked, and by December I couldn't look at it. The headline said
"Your day, organized by Artificial Intelligence", with the last two
words in red. Under it, a fake macOS window looped every eight seconds,
showing an AI sorting tasks about rotating server keys and AWS
credentials. For a planner made for students.

Around it was the full kit. Inter, the default font of half the
internet. Red and green glows blurred into the background, a grid,
particles that followed the scroll, a scroll progress bar, rounded cards
with soft shadows, and arrows in every button. Nothing in it was wrong.
Nothing in it was RedCheck either. Swap the logo and it could sell
anything with "AI" in the name.

## Write the direction down first

Before changing a pixel, I wrote down what RedCheck should look like,
in a section that both web repos (the app and the landing) share
word for word. A change in one needs the other.

The positive part is short. RedCheck is the red check of a corrector's
pen on a dark desk. Brand red and green, white and two dark tones, and
no other hues unless data needs them. Fraunces for display, used big;
Atkinson Hyperlegible Next for everything else. Square edges or a
small radius, chosen by hierarchy. And one memorable element, the check
drawn as a pen stroke, where all the boldness goes. The rest stays
quiet.

The longer part is a list of things to never do:

- long dashes, angle quotes and curly quotes;
- emojis as icons or decoration;
- arrows in buttons or links;
- ALL CAPS labels above headings;
- numbered markers on things that aren't a sequence;
- one word accented in a headline;
- the same rounded card with a soft shadow for everything;
- fade and slide up on every section;
- "label: explanation" lines in copy.

Most of that list describes the old landing. It also describes what
generated UI looks like by default, which is the point. Agents write
most of RedCheck's code now ([part 19](/blog/redcheck-harness/)), and
an agent left alone reaches for exactly those things. The list exists so
I can point at a line instead of arguing taste.

## One mark

The new hero is a task list on ruled paper, with a little grain. The
first task gets crossed out by a red pen, word by word, and a check is
drawn next to it. That's the only thing on the page that moves on its
own.

![RedCheck's landing in June and in December. June: a dark page with "Your day, organized by Artificial Intelligence" in bold sans, the last two words in red, and a fake app window. December: a light page with "Your day, in the right order." in a large serif, and a ruled task list where the first task is crossed out in red with a hand-drawn check.](./landing-before-now.webp "June and December.")

The first version of that hero was tidy and flat; a plain background,
a thin check, the same serif for the headline and the tasks. After
comparing it with the references (sites with confident type, strong
contrast and hand-made marks), it got a surface, a bolder inked pen and
a clear contrast between the serif headline and the sans tasks. The
checkboxes went away. On paper, you don't tick a box; you cross the
line out.

The strike took more iterations than anything else. A line drawn over
a whole sentence breaks when the sentence wraps on a phone, so the pen
now strikes each word separately and follows the text at any width. It
had to sit on the ruled lines, at the middle of the words, and the
check had to land beside the last one. Small things that are obvious
when wrong.

## A notebook, not a template

The rest of the page became bands of one notebook. Full-width
sections that change tone hard instead of a column of cards. Features
became slides, one at a time, with their name, a sentence and a framed
screenshot, passing on their own with the pen line underneath as a
progress bar. Swiping and dragging pass them too. The AI chat example
plays in a small window, in a loop. The founder story moved to its own
About page.

![RedCheck's landing on a phone in light mode: the wordmark and a two-line menu button, "Your day, in the right order." in a large serif, the green "Try the demo" button, and the ruled list with "Networks lab" crossed out in red.](./landing-phone.webp "On a phone, the tasks get shorter names.")

Connecting an assistant ([part 23](/blog/redcheck-mcp/)) became the
first feature slide, and `/connect` got its own page in the same bands;
pick your assistant, and the pen draws a line under it.

127 commits in six days, and almost every one of them has a spec
committed right before it. One of those specs has a sentence I'm not
proud of. An earlier part had been marked done without anyone looking
at the page, while the dev server was serving stale styles. From then
on, a screenshot is part of the work. Nothing is done until it has
been seen, at phone and desktop width, in both themes.

## The same rules for words

The never list isn't only visual. The copy in the app and the landing
had the same tells; long dashes, angle quotes in the Spanish texts,
arrows in menu paths (`Settings → Connected apps`), and paragraphs where
a sentence would do.

So both got a copy purge. No long dashes, straight double quotes only,
menu paths in words ("Open Settings and go to Connected apps"), and
nothing over 160 characters outside the legal pages. A test in each
repo checks every string, so a new one can't bring them back.

The first purge taught me something. It replaced most long dashes with
colons, and the result read just as mechanical. A colon after every
label is the same tell in a different character. A second pass rewrote
those texts with a period, a comma or a semicolon, or just rewrote
them so they read like a person wrote them.

## And for the agents

The rule that lasts is the one in the gate. The harness now refuses
any write, commit message or pull request that adds an arrow, a long
dash, an emoji or a quote other than the plain double quote. Colons in
prose are rationed instead of banned; each text may add one
"label: explanation" colon, plus one more for each semicolon it adds.
An agent that writes a long dash gets a denial that says which
character, and what to use instead.

It's a strange rule to put in a security tool, and it's one of the most
useful. A design direction in a document is a wish. In the gate, it's
how the next thousand strings get written.

## What I took away

- Write the design direction before the design. Most of it will be a
  list of things you'll say no to.
- Spend the boldness on one element. Everything else is calmer because
  of it.
- Nothing is done until someone has looked at it, in every width and
  theme it ships in.
- Swapping one tell for another isn't a fix. A colon isn't a better
  dash.
- If agents write your copy, put your style where they can't ignore it.

The new landing is at [redcheckapp.com](https://redcheckapp.com).
