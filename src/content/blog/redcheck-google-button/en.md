---
title: "A button I don't own"
description: "Sign in with Google came back to RedCheck after three months hidden. Then it took five fixes in one afternoon to make a button that lives in Google's iframe follow the app's language and theme."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 22
  arc: "Working with Agents"
topics: [frontend]
---

"Sign in with Google" shipped in RedCheck on September 10 and was hidden
the same day. The Google Cloud project's consent screen still declared
the scopes from an old idea (syncing with Google Calendar), so Google
flagged it as "requires verification", and every real sign-in ended on
Google's error page. I hid the whole section behind a hardcoded flag
and left everything else in place; the backend endpoint, the
environment variables and the button.

On December 6 the consent screen stopped asking for verification. The
plan was a one-line change; flip the flag. It took the afternoon.

## A warning I'd already been given

The day before, the first night run of the harness
([part 19](/blog/redcheck-harness/)) had left a note in its morning
report. The type check failed on the login page; the code passed a
`locale` prop to Google's button component, and that component doesn't
accept one. Nothing had caught it because the production build doesn't
type-check.

So the first commit of the day removed the prop. It also removed the
only thing that had been trying, unsuccessfully, to set the button's
language.

## The wrong language

With the button back, it was always in Spanish, even with RedCheck in
English. In the React library I use, the language doesn't go on the
button. It goes on the provider that loads Google's script, which adds
it to the script URL. And the provider memoizes its context without the
language in its dependencies, so changing the prop later does nothing.
The provider has to be remounted when the language changes.

Same commit, second bug. Switching between light and dark made the
button jump. The theme is one of the button's options, so every theme
change re-renders it, and Google replaces the iframe. With no fixed
width, the new iframe is sized from its content, and the layout moves
while it loads. I gave it a fixed width.

## The bounce

The layout stopped moving, but the button still visibly bounced on
every theme or language change. Everything else on the card stayed
still; only the Google button flickered.

A fixed box can't hide this one. Every change makes Google throw away
the iframe and load a new one from its servers, and the blank moment
while it loads is the bounce. The only way to avoid the blank moment is
to never reload the iframe.

So the page now renders four buttons, once each; Spanish and English,
light and dark, stacked in the same box. A theme or language change
only switches which one is visible, with CSS. Nothing reloads. That
meant dropping the library's button component and calling Google's
`renderButton` directly, because the component takes its language from
the provider, one language per provider.

## The logo

Now it was still and in the right language, and something else showed.
The "G" was bigger in light mode than in dark mode.

That's Google's design, not a bug. The dark style draws the G inside a
white circle; the light style draws a bare G, which is larger. The
button is Google's iframe, so the page can't resize anything inside it.

The quick decision was to use the dark style in both themes, so the G
was always the same size. It looked wrong in light mode; a black button
on a white card.

## My own button

What I actually wanted didn't exist among Google's options; the G
inside its white circle, in both themes, with the rest of the button
light in light mode and dark in dark mode.

So I drew it. RedCheck's login now shows its own button, and Google's
real button sits exactly on top of it, fully transparent. You see mine;
you click Google's. The sign-in flow doesn't change at all, and the
backend never knew anything happened.

![RedCheck's login card in light and dark mode side by side. Below the Demo button, "Continue with Google" in a light button on the left and a dark one on the right, both with the same G in a white circle.](./login-light-dark.webp "The same button in both themes. What you see is mine; what you click is Google's.")

This has known costs, and I wrote them into the spec before doing it.
It goes against Google's brand guidelines for the button. And whether
the click still reaches the invisible iframe can only be checked in a
real browser, by hand; no unit test can click through Google's iframe.

## Why it took five tries

Each fix was correct for the problem in front of it. The trouble was
the order. I fixed the symptom I could see (wrong language, then a
jump, then a bounce, then a logo) without stepping back to ask what I
actually controlled.

The answer was almost nothing. The button is a document from another
origin inside my page. I can choose among three styles, a few sizes and
a language, and that's it. Every fix up to the fourth was negotiating
with that iframe. The last one stopped negotiating and kept only the
part I couldn't replace; the click.

## What I took away

- Read the agent's notes. The night run had flagged this exact button
  the day before.
- When a component isn't yours, list what you actually control before
  fixing anything. With Google's button, it's a short list.
- A reload you can't see coming is a bounce you can't hide. If the
  content comes from someone else's server, render it once.
- Writing down a trade-off before you accept it makes it a decision
  instead of an accident.

You can sign in to RedCheck with Google again. In your language, in
your theme, and without the button jumping.
