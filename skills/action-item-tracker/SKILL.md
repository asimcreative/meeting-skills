---
name: action-item-tracker
description: Turns vague meeting tasks into action items that get done, each with a verb, one owner, an agreed due date and a clear finish line, then sets up an action item tracker and a follow-up routine so overdue items are raised before the next meeting. Use when someone asks for an "action item template" or "action items tracker", says "nobody does their actions after meetings", wants to "follow up on meeting tasks" or "assign action items", or pastes a list of tasks from meeting notes.
license: MIT
---

# Meeting Action Items: Write, Track and Follow Up

Most action items fail at the moment they are written. "Look into pricing (team)" has no finish line and no single owner, so nobody does it and nobody feels guilty. This skill rewrites actions so they can be done and checked, and sets up a light routine for chasing them.

## The four parts of a real action

| Part | Rule | Weak | Strong |
| --- | --- | --- | --- |
| Verb | Starts with a concrete verb | Pricing | Send three pricing options |
| Owner | One person, by name | Marketing | Hina |
| Due | A date, not "soon" or "next week" | ASAP | Thu 14 May |
| Done when | What exists when it is finished | Look into it | A one-page comparison is shared in the team channel |

An owner may need help from others. Name the helpers in the notes, but keep one owner. Two owners means each assumes the other has it.

## Rewriting a rough list

When the user pastes notes or a list of tasks:

1. Separate real actions from ideas, wishes and open questions. "Maybe we should redo the website" is not an action until someone agrees to a first step.
2. For each action, fill the four parts. Where the source gives no owner or date, do not invent one. Mark it "Owner: needed" or "Due: needed" and list these for the user.
3. Split big actions into a first step that fits before the next meeting. "Redesign onboarding" becomes "Draft three onboarding problems from support tickets, by Friday".
4. Check that the owner was in the meeting or has been asked. Assigning work to someone absent, without telling them, is one of the most frequent reasons actions are dropped. If the owner was absent, the action stays "Owner: to confirm" until that person has agreed.

## Tracker layout

Keep one list per team or recurring meeting, in the tool the team already uses.

```text
| ID | Action | Owner | Due | Done when | Status | From meeting | Last update |
| A-031 | Send three pricing options | Hina | 2026-05-14 | One-page comparison shared in team channel | Open | Weekly 2026-05-07 | |
```

Status values: Open, In progress, Blocked (with what), Done, Dropped (with reason). Dropped is allowed and healthy. A list where nothing is ever dropped is usually full of dead items.

## Follow-up routine

- **Same day:** the actions go out with the notes, so each owner sees theirs in writing.
- **Mid-way:** for actions due in more than a week, a short check halfway. "Still on track for the 14th?" One line, no blame.
- **One day before due:** a reminder to the owner only, not the whole group.
- **At the next meeting:** review only items that are overdue or blocked. Do not read out every done item; mark them done in the tracker.
- **Overdue twice:** the chair asks the owner privately whether the action is still the right one, whether they have time, or whether it should be reassigned or dropped.

## Handling a blocked action

Ask the owner three things: what is blocking it, who can unblock it, and what the new date is. Write all three in the tracker. A blocked item with no unblocker named will stay blocked.

## Traps

- **Actions owned by "all".** Replace with one owner who gathers from the others.
- **Due dates set by the chair alone.** Ask the owner when they can do it. A date they chose is a date they defend.
- **Tracker updated only in meetings.** Then it is stale six days a week. Owners update their own rows.
- **Public shaming of overdue items.** It makes people avoid taking actions at all. Raise misses one to one first.
- **Too many actions per meeting.** If a single meeting produces many actions for one person, check the owner's load before the meeting ends.
- **Dates with no time zone or no year.** "Friday" means different days to a team spread across time zones, and "14/05" reads differently by country. Write the full date, and the time zone if a time matters.
- **A "done when" only the owner can judge.** Test each one: could someone else look and say whether it is finished? "Improve the FAQ" fails; "Add answers to the five most asked support questions to the FAQ page" passes.

## Report back to the user

Give the rewritten list, the questions about missing owners or dates, and the tracker rows ready to paste. Sending reminders, messaging owners, or editing a shared tracker are all actions on the user's behalf: draft them, show them, and act only after the user says yes. Do not assign work to anyone the user has not confirmed.
