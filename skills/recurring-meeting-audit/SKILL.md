---
name: recurring-meeting-audit
description: Audits a person's or team's recurring meetings to decide which to keep, shorten, hold less often, replace with a written update or end, using an inventory, the person-hours each costs per week and a short attendee survey. Use when someone says "I have too many meetings", "meeting overload", "calendar audit", "which meetings should we cancel", "reduce meeting load" or "no time for real work", or wants to reset a team's meeting rhythm.
license: MIT
---

# Recurring Meeting Audit: Cut Meeting Overload

Recurring meetings are created for a reason and then outlive it. Nobody wants to be the one who cancels, so they stay. This skill puts every recurring meeting on one list, works out what each costs in time, asks the people who attend whether it still earns its place, and proposes changes.

## Scope it first

- Whose meetings: the user's own calendar, a team's shared meetings, or a whole department's?
- Over what period? Two to four typical weeks gives a fair picture. Avoid holiday weeks.
- What power does the user have? They can change meetings they own. For others' meetings, they can only decline or suggest. Say this clearly at the start.
- Are there meetings that cannot change, such as legally required or contractual ones? List them and leave them out of the cut.

## Build the inventory

For each recurring meeting, record:

| Field | Example |
| --- | --- |
| Name | Product weekly |
| Owner | Bilal |
| Frequency | Weekly |
| Length | 60 min |
| Attendees | 9 |
| Purpose stated in the invite | "Sync" |
| What it actually produces | Status updates; a decision about once a month |
| User's role | Attends, rarely speaks |

The "actually produces" column is the most useful. Fill it from the user's honest memory or past notes, not from the invite text.

## Work out the cost

Use time, not salary, unless the user asks otherwise and supplies their own figures.

```text
person-hours per week = attendees x length in hours x meetings per week
```

For the example: 9 x 1 x 1 = 9 person-hours each week. Add the time to prepare and the gap around the meeting if the user wants a fuller picture. Sort the list by person-hours. The top few usually hold most of the cost.

Show the saving the same way. If the product weekly becomes a 45 minute meeting every two weeks for 6 people, the new cost is 6 x 0.75 x 0.5 = 2.25 person-hours a week, a saving of 9 - 2.25 = 6.75 person-hours a week. Use 0.5 meetings per week for fortnightly and about 0.23 for monthly (12 meetings over 52 weeks).

## Ask the attendees

For meetings the user owns, a short anonymous survey gives better data than guessing. Keep it to three questions per meeting:

```text
1. Does this meeting help you do your work? (Yes / Somewhat / No)
2. Could it be shorter, less often, or written instead? (Shorter / Less often / Written / Keep as is)
3. What is the one thing it is most useful for?
```

Tell people the results will be used to change meetings, then do so. A survey followed by no change makes the next one pointless. Draft the survey for the user; sending it needs their OK.

## Decide for each meeting

Use one of five outcomes:

- **Keep:** it produces decisions or work that would not happen otherwise.
- **Shorten:** the useful part fits in less time. Set the new length and tighten the agenda.
- **Less often:** weekly to fortnightly, fortnightly to monthly. Often fine when most weeks have nothing new.
- **Replace with writing:** it is mostly one-way updates. Move it to a written update with a deadline and keep a slot for questions, as described in the meeting-need-check skill.
- **End:** its original purpose is gone. Say thanks and end it.

Also check the invite lists. A meeting may be worth keeping while half its attendees should become "read the notes".

A useful option is a trial: pause the meeting for a month and see if anyone misses it. Agree the restart condition in advance.

## Present the result

Give the user a table: meeting, current cost, proposed change, new cost, and who must agree. Show the total person-hours saved per week. Draft the message to each meeting's owner or group explaining the change and the reason.

## Traps

- Cutting meetings that build trust in a remote team. A short social or one-to-one slot may look "unproductive" and still be vital. Ask before cutting those.
- Removing the only forum for decisions. If a meeting is ended, say where its decisions will now be made.
- Changing everything at once. People lose track. Roll changes out over a few weeks.
- Promising anonymity a small group cannot have. In a meeting of four people, free-text answers are often easy to trace. Say so in the survey, or collect answers through someone outside the group.
- Declining others' meetings without a word. It reads as rude. Offer the owner a reason and an alternative.

## Before acting

The agent reads and lists calendar data only with the user's permission, and does not cancel, decline, shorten or edit any meeting by itself. Every change to the calendar, and every message to attendees, is shown to the user and done only after they agree.
