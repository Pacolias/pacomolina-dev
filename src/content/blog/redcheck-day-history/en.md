---
title: "Flipping back the pages"
description: "RedCheck now lets you flip back through past days like a paper planner. Why a past day has to be a stored photo instead of a query, how to make it immutable by construction, and the time zone bug it uncovered."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 20
  arc: "Working with Agents"
topics: [backend, frontend]
---

In my paper planner I could always flip back to last Tuesday and see
how the day had ended: what I crossed out, what I copied to the next
page, what was already late. RedCheck started as a copy of that notebook
([part 1](/blog/redcheck-before-first-commit/)), but it only ever showed
today. Yesterday was gone.

The request was simple to say. Show me any past day the way it looked
when it ended, with completed tasks ticked, pending ones unticked and
the overdue ones in red. And nothing in it can change. Only today is
editable.

## A query isn't a photo

The obvious version is a query. Take the user's tasks, filter by dates,
and draw them as they would have looked on that day. RedCheck has the
dates for it; when a task was assigned, completed and deleted.

It doesn't hold up. Titles, deadlines and subjects get edited after the
fact, so last Tuesday would show this morning's titles. Un-completing a
task clears its completion date, so a task you finished on Tuesday and
reopened on Friday would vanish from Tuesday. And the trash empties
itself; a deleted task is purged for good after 24 hours, so the past
would slowly lose rows.

A past day has to be a photo. Taken once, stored, and only read
afterwards.

## Snapshots

Every night at 00:00:30, right after the routine generator, a job goes
through every user with at least one task and stores a snapshot of the
day that just ended. The snapshot is the dashboard exactly as it would
have been served at 23:59:59, frozen into a JSON document; every
subject with its name, and every task with its title, description,
priority, deadline and a status. `COMPLETED` if it was completed that
day, `OVERDUE` if it was still pending with its deadline already gone,
`PENDING` otherwise. Plus a small summary with the counts.

Everything shown is copied, never referenced. Renaming a subject
tomorrow doesn't rename it in last week's snapshots, and that's the
whole point.

The live snapshot reuses the dashboard's own code to build the list.
That's deliberate. If the snapshot had its own logic, sooner or later it
would disagree with what the user actually saw that day.

## Immutable by construction

"We never update snapshots" is a convention, and conventions get broken
by the next person who writes a convenient bulk query, or the next
agent. I wanted it to be hard to break by accident.

- **The entity can't be updated.** It's marked `@Immutable` in
  Hibernate, and every column is `updatable = false`.
- **The repository can't delete.** It extends Spring Data's plain
  `Repository`, not `JpaRepository`, and only declares lookups and an
  insert. There's no `delete`, no `save` that overwrites, no bulk query
  to misuse.
- **Creating twice does nothing.** There's a unique key on user and
  date, and storing a snapshot for a day that already has one is a
  no-op. It never overwrites, live or not.
- **The API is read-only.** `GET /tasks/history` returns the first and
  last dates; `GET /tasks/history/{date}` returns one day. Any other
  method gets a `405`.

The only way a snapshot disappears is deleting the account, through a
cascade at the database level.

## Days nobody photographed

The feature shipped in December, but people had months of tasks before
that. Leaving all of it blank felt wrong, so on startup the backend
rebuilds every missing day, from each user's first task up to
yesterday, using the query approach I had just rejected.

That isn't a contradiction, as long as it says what it is. A rebuilt
day is stored exactly like a live one, just as immutable, but marked
`RECONSTRUCTED`. The query is careful about what it can know. A task
counts if it existed by the end of the day, hadn't been deleted yet,
and hadn't been completed on an earlier day. A task completed later
shows as it was that night, pending or overdue. Subjects only appear if
they had a task that day, because subjects have no creation date to
reconstruct from.

The same catch-up runs after every nightly job, so a night the job
missed (a deploy at the wrong moment, a crash) gets filled in the next
day, marked as reconstructed. Days with no tasks get an empty snapshot,
so the frontend can walk day by day without gaps.

## Which midnight?

Writing "the day that just ended" made me ask which day. The answer
was embarrassing. Production had never had a time zone configured.
The JVM ran in UTC, so every "today", every "end of day" and every
scheduled job ran on UTC time. RedCheck's users are in Spain. The
midnight routine generator had been running at one or two in the
morning, depending on the season, since launch.

Nobody noticed because nothing visible depended on the exact hour. A
snapshot of "the day" would have.

The backend now sets `Europe/Madrid` as its default time zone in one
place, first thing in `main`, before Spring starts, so it holds in every
environment without depending on Docker or compose settings. The
schedulers moved to the real midnight. Deadlines, which come from the
browser in local time, are now compared against local time too, so the
overdue check is correct around midnight for the first time.

Old timestamps were written as UTC wall-clock time and I didn't convert
them. The only effect is that reconstructed days can be off by an hour
or two around midnight, and those days already say they're
approximations.

## Flipping in the app

On the frontend, history lives in the same Tasks panel as today, not on
a separate page. A date header sits on top of the list with `‹` and
`›`. Going back swaps today's list for the snapshot, and today's state
(an open form, a search) is still there when you return.

![RedCheck's Tasks panel on a past day: "Saturday, Dec 12" between two arrows, "Read only" and "Back to today" above the list, a completed task ticked and struck through, two pending tasks, and an overdue one in red at the bottom.](./past-day.webp "A past day. Nothing on it is a button.")

The past day is read-only by construction too. Its components render
no control that changes anything; checkboxes are plain elements, not
buttons. They don't even import a function that could write. The only
interactive things are the arrows, the date picker and "Back to today".

You can flip with the arrows, with `←` and `→` on a keyboard, or with a
horizontal swipe on a phone, which plays a short page turn. The day
lives in the URL, so reloading keeps it and the back button returns to
today in one step. The previous day is fetched in the background while
you look at the current one, so flipping back feels instant.

The first version used the browser's native date picker to jump to a
date. It didn't match the app and some browsers placed it half off
screen, so I replaced it with a small calendar drawn by the app, limited
to the days that have a snapshot. The agenda's "go to date" now uses the
same one.

![The day navigator with its calendar open on December 2026: the 7th selected in red, today the 14th outlined, the days after it greyed out, and a "Today" link.](./day-picker.webp "Jumping to a date. Future days can't be picked.")

After a week of real use I removed text, not added it. The first
banner said "This is how your day ended" with a summary line under it.
Now it says "Read only" and "Back to today", and the list speaks for
itself.

## What I took away

- If the past matters, store it. Rebuilding history from live data
  gives you today's version of yesterday.
- Make immutability a property of the code, not a promise. A repository
  without a delete method can't be misused.
- An approximation is fine when it's labeled as one.
- Check your server's time zone before you build anything that says
  "today".
