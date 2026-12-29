---
name: agenda-builder
description: Builds a meeting agenda where every item is a question with a lead, a time box, a type (decide, discuss or inform) and the pre-read people need, ordered so the hard items get fresh minds and the times add up to the slot. Use when someone asks to "write a meeting agenda", wants a "meeting agenda template" or an "agenda for a team meeting", asks "how long should each agenda item take", or has a list of topics and an invite to send.
license: MIT
---

# Meeting Agenda Builder

An agenda is a promise about how people's time will be spent. A list of topics ("Budget", "Hiring", "Q3") promises nothing, so the meeting drifts. This skill turns topics into items that each say what the group will produce, who leads it and how long it gets.

## What to collect

- The meeting's single purpose, in one sentence. If the user does not have one, use the meeting-need-check skill first.
- Length of the meeting and whether it can be shortened.
- The list of topics the user has in mind, and who raised each one.
- Attendees and their roles, especially who decides what.
- Any fixed constraint: a deadline, a person who must leave early, a guest who joins for one item.
- Whether attendees will realistically read a pre-read before the meeting. Ask; do not assume.

## Rewrite each topic as an item

For every topic, fill in five fields.

| Field | What to write | Example |
| --- | --- | --- |
| Question | The question the group answers, ending in "?" | Which of the two vendors do we sign with? |
| Type | Decide, Discuss (input for an owner), or Inform | Decide |
| Lead | One person who presents and drives the item | Sana |
| Time | Minutes, including discussion | 20 |
| Prep | What to read or bring, with a link | Comparison sheet, 2 pages |

Rules that keep the fields honest:

- A "Decide" item names who decides and how (see the decision-method-picker skill). "The group" is not an answer unless the group has agreed to vote or reach consent.
- An "Inform" item longer than five minutes should usually move to a written note. Keep it only if people are likely to ask questions.
- If a topic hides two questions, split it into two items.
- If nobody will lead an item, drop it. Unowned items eat time and end with nothing.

## Time boxing

Estimate each item, then check the total against the slot.

- Start with the time the lead thinks they need, then add about half again for questions. Leads underestimate.
- Keep the first two to three minutes for the purpose, the outcomes wanted and any change to the agenda.
- Keep the last five minutes for reading back decisions and action items. This is the slot most often lost and the one that makes the meeting worth having.
- If the total runs over, cut or move items. Do not squeeze every estimate; that only hides the overrun until the meeting.
- A meeting of 25 or 50 minutes instead of 30 or 60 gives people a gap before their next call. Suggest it; let the user decide.

## Order the items

1. Items with a hard deadline or a guest who must leave.
2. The hardest decision, while energy is high. Do not leave it for the end where it gets rushed.
3. Discussion items that feed later decisions.
4. Short inform items last, so they can be dropped to a written note if time runs out.

Put dependent items in order: if item 4 depends on the answer to item 2, item 2 comes first.

## The agenda format

```text
[Meeting name], [date], [start to end time and time zone]
Purpose: [one sentence]
By the end we will have: [decisions or outputs, as a short list]
Pre-read: [links], please read by [day and time]

1. (3 min) Purpose and agenda check. Lead: [chair]
2. (20 min) DECIDE: Which vendor do we sign with? Lead: [name]. Decider: [name]
3. (15 min) DISCUSS: What should the launch date be? Input for: [owner]
4. (5 min) INFORM: Office move dates. Lead: [name]
5. (5 min) Read back decisions and actions. Lead: [note taker]

Not on this agenda: [topics deliberately left out, and where they will be handled]
```

The items in this example add up to 48 minutes, so it fits a 50-minute slot with two minutes spare. Always add the minutes yourself before handing the agenda over; an agenda that totals more than the slot is a frequent error in drafts.

The "Not on this agenda" line prevents the same topic from being raised again at item 1. It also shows people their topic was heard.

## Common traps

- **"Any other business" as a final item.** It invites surprise topics with no prep. If the user wants it, cap it at five minutes and say that anything needing a decision goes on the next agenda.
- **Agenda sent the morning of the meeting.** People cannot read a pre-read they received an hour before. Suggest sending at least one working day ahead, or the night before for a short meeting.
- **Too many items.** More than five or six real items in an hour usually means none of them gets enough time.
- **Status round as the main item.** Each person reporting in turn is better done in writing before the meeting.

## Check and hand over

Before you hand the agenda over, check that:

- Every item is a question with a type, a lead and a time.
- The times add up to the slot, with the opening and closing slots kept.
- Every Decide item has a named decider.
- Pre-reads are linked and have a read-by time.

Give the user the agenda as text they can paste. If they ask you to send it, add it to an invite or edit an existing invite, show the final version and get their OK first.
