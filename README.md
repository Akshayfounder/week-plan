# Week Plan

Turns a topic list, the hours you actually have, and an exam date into a dated revision schedule with spaced reviews already booked. Runs in the browser, no server, no model, no account.

## What it does

You give it three things:

- topics, one per line, with an optional weight from 1 to 3
- the hours you really have each day, starting today (a 0 means a day off)
- a start date and an exam date

It gives back a day-by-day plan: which topic to study when, when each review falls, how many hours each day uses, and a `.ics` file you can import into any calendar.

## Rules it follows

1. A day with no hours gets nothing, not a catch-up pile.
2. Every topic is first seen before it is reviewed.
3. A review lands 1, 3 and 7 days after the first pass, if there is room before the exam.
4. The heaviest topic goes first while the week is still fresh.
5. A day is never filled past the hours you gave it.
6. Nothing is scheduled after the exam date.

If the hours do not stretch to every topic, it says so plainly rather than pretending: the count of topics that never got a first pass is shown on its own.

## Why it is built this way

The plan is a pure function of what you type. Same inputs, same schedule, every time, and you can read the six rules and check any line of the output against them. That matters for a study plan: you need to trust the schedule enough to follow it, and you need to see why a topic did not fit instead of wondering what the tool was thinking.

It works offline, keeps nothing, and has no dependencies. One HTML file.

## Run it

Open `index.html` in a browser. That is the whole install.

## Screenshot

`shot.png` in this repo shows the example plan: five botany topics, a mix of two-hour and one-hour days, one day off, and the three reviews that fit before the exam.

## Licence

MIT.
