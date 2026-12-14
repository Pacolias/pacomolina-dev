---
title: "RedCheck, by talking"
description: "RedCheck now has an MCP server, so Claude, ChatGPT or Gemini can use your planner. Why it's a thin layer over the API, how each user signs in with OAuth, the token an assistant gets, and the first real sign-in that said it had expired."
date: 2026-12-07
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 23
  arc: "Working with Agents"
topics: [ai, backend]
---

Most of my planning doesn't start in RedCheck. It starts in a chat.
"I have three exams in two weeks and a lab due Thursday; help me spread
it out." The assistant gives me a good plan, and then I copy it into
RedCheck by hand, task by task.

That last step shouldn't exist. Since December 7, Claude, ChatGPT and
Gemini can use RedCheck directly, through an MCP server at
`mcp.redcheckapp.com`. You can ask what's overdue, turn a list you
dictate into tasks, plan the day with SmartCheck AI, keep notes or move
things around the calendar, by talking.

## A thin layer

MCP (Model Context Protocol) is the standard way for an assistant to
call tools in another service. An MCP server declares its tools, the
assistant decides when to call them, and the server does the work.

The first decision was what the server would not do. It never touches
the database. Every tool is a call to the same REST API the web app
uses. So who owns what, validation, and the special rules for the demo
accounts all stay in the backend, written once. If the MCP server had
its own path to the data, every rule would need a second copy, and the
copies would drift apart. I'd just spent a post on what happens when
logic is copied ([part 18](/blog/redcheck-routine-days/)).

Before writing a tool I asked an agent for an inventory of every
endpoint the backend exposes, as a read-only investigation. Two things
came out of it.

**The errors weren't usable.** Almost every error the services threw,
from "task not found" to "this subject already exists", reached the
client as a generic 500. A person can shrug at "something went wrong";
an assistant needs to know whether it asked for the wrong thing or the
server is down. So the backend
got a global error handler that answers in one standard format
(RFC 9457's `ProblemDetail`), with field errors when validation fails.
A resource that doesn't exist and one that belongs to someone else
return the same 404, so nobody can learn that another user's task
exists. The MCP server passes the backend's message to the assistant,
and never the body of a 5xx, which might hold internals.

As a side effect, the registration page finally tells you the real
reason it failed. Before, every failure said your email was taken, even
when it was the username, or the server was down.

**The API had shapes an assistant would trip on.** Updates replace
whole objects, so "change the deadline" would wipe every field the
assistant didn't send. The server's update tools read the current
object, change only what was asked, and send it back. Tasks live under
their subject in the API, so every listing returns both ids together.
And subjects can be named instead of looked up; an unknown name is an
error that lists the existing ones, and a subject is never created by
accident.

## What it offers

Thirty-nine tools across tasks, subjects, routines, the calendar, notes,
the trash and SmartCheck AI. Each one carries MCP's hints (read-only,
destructive, idempotent), so an assistant can ask before deleting.
Deleting a task moves it to the trash; deleting a note is permanent,
and is marked as destructive.

There are also a few prompts, ready-made starting points like "plan my
day", "brain dump", "end of day" and "weekly review", and a guide
resource that explains how RedCheck works, so the assistant doesn't
have to guess that a routine is a template and not a task.

## Signing in

The first version took one token from its configuration. That works for
me on my laptop, and for nobody else. To add RedCheck to Claude.ai or
ChatGPT, each person has to sign in with their own account. That's
OAuth, and that's where most of the work went.

The MCP spec describes the flow, and the server follows it. It's its
own authorization server. A client that connects without a token gets
a 401 pointing to the server's metadata, registers itself, and sends
the user to a RedCheck login page. The user signs in (with a password
or with Google), sees what's being asked, and allows it. The client
gets a code, exchanges it with PKCE, and receives a token.

The interesting part is which token.

## Not the web app's token

The web app's session is a JWT that lasts 24 hours and opens
everything the user can do. That's the wrong thing to hand to an
assistant for months. So the backend got a second kind of token, made
only for this.

- **It lasts 90 days**, and there are no refresh tokens. When it
  expires, the assistant asks you to sign in again.
- **Only its hash is stored.** The plain token is returned once, to
  the client, and never written anywhere on my side.
- **It opens less.** It can't reach account settings, the password, the
  admin routes or the token endpoints, so a leaked token can't mint
  more tokens or delete the account.
- **You can revoke it.** Settings has a new "Connected apps" section
  with each app, when it was connected, last used and when it expires,
  and a Revoke button. The server caches token checks for 60 seconds,
  so a revocation takes effect within a minute.
- **The demo is read-only.** The demo accounts are shared by everyone
  who tries RedCheck. Through MCP they can read but not write, so one
  assistant can't wreck the demo for everybody else.

The web JWT only lives for the length of the sign-in, kept in memory
on the pending request, and is never written down.

## "This sign-in has expired"

The first real sign-in from Claude.ai worked. Claude listed the tools
and could read my tasks. And the browser showed "This sign-in has
expired".

The log explained it. The consent form had been posted twice. The first
post approved the sign-in and redirected back to Claude with the code.
The second found the sign-in already used and showed the expired page.
A double click, a reload or the back button all do that, and the page
read as a failure when the connection had worked.

Worse, with a fast double click, the browser can drop the first
response. Then the redirect with the code is lost, and the connection
really does fail.

Now a finished sign-in is remembered for ten minutes (its id, its
redirect and its code; never the token). A repeated submit while the
code is unused redirects to the same place again. Once the code has
been exchanged, it shows a "done" page instead of an error.

## Finding it

A feature nobody finds doesn't exist. The first version mentioned the
server in one line at the bottom of Settings, and "add a connector with
this URL" means nothing to most people.

![RedCheck's "Use RedCheck from your AI" guide: the connector URL with a copy button, tabs for Claude, ChatGPT and Gemini, and four numbered steps for Claude.](./connect-modal.webp "The in-app guide. Every assistant has the same four steps.")

Now there's a guide with the steps for each assistant, reachable from
the sidebar, the command palette, the last step of onboarding and a
card on the dashboard that hides itself once you've connected something.
The landing has a public `/connect` page with the same steps, a URL you
can send to someone.

![The Connected apps section of RedCheck's Settings in dark mode, with no apps connected yet, the connector URL and a "How to connect" button.](./connected-apps.webp "Settings, Connected apps. Where you revoke an assistant's access.")

## What I took away

- Keep the MCP server thin. Every rule it reimplements is a rule that
  can drift.
- Assistants read error messages. Make them say what happened and what
  to do.
- Don't give an assistant your session. Give it a token made for it;
  longer, narrower and revocable.
- Real users double-click. A form that can only be submitted once has
  to survive being submitted twice.

If you use Claude, ChatGPT or Gemini, the steps are at
[redcheckapp.com/connect](https://redcheckapp.com/connect).
