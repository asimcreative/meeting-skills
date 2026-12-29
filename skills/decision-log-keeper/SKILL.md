---
name: decision-log-keeper
description: Sets up and maintains a decision log (decision register) that records what a team decided, when, by whom, why, which options were rejected and when to review it, so decisions stop being remade and new people can find the reasoning. Use when someone asks for a "decision log template" or "decision register", says "we keep revisiting old decisions" or "why did we decide this", asks "how do I record decisions", or wants to pull decisions out of past meeting minutes into one place.
license: MIT
---

# Decision Log Template and Upkeep

Teams forget why they decided things faster than they forget what they decided. Six months later someone asks "why do we do it this way?", nobody remembers, and the debate starts again from zero. A decision log is a plain list that answers that question in one place. It is cheap to keep and it saves whole meetings.

## Set-up questions

- Who will read and write the log? One team, several teams, a board?
- Where does the team already work? A shared document, a spreadsheet, a wiki or a tracker. Put the log where people already look; a separate tool tends to be forgotten.
- What size of decision belongs in it? Agree a bar, for example "anything that changes how others work, costs over an agreed amount, or would be costly to reverse".
- Who is the keeper? One named person updates the log after each meeting. Shared ownership usually means nobody does it.

## The fields

| Field | What goes in it |
| --- | --- |
| ID | A short number, so people can cite it ("see D-014") |
| Date | When the decision was made |
| Decision | One sentence, stated so it can be followed. "We will use supplier A for packaging from 1 March", not "Packaging discussed" |
| Context | Two or three lines on the problem and the constraints at the time |
| Options considered | The serious alternatives, one line each |
| Reason | Why this option won. The most important field and the one most often left blank |
| Decided by | A name or a body, and the method (decider, consent, vote) |
| Consulted | Who gave input |
| Status | Proposed, Decided, Superseded by D-xxx, Reversed |
| Review date | When or under what condition to look at it again |
| Link | Minutes, pre-read or thread where it was discussed |

Start with fewer fields if the team will not fill in eleven. The minimum is: ID, date, decision, reason, decided by, status.

## Writing a good entry

Here is a hypothetical example.

```text
D-014 | 2026-03-02 | We will hold the weekly team meeting on Tuesdays at 10:00 instead of Mondays.
Context: Monday meetings ran before weekend issues were sorted; three people in another time zone missed the old slot.
Options: keep Monday 09:00; Tuesday 10:00; replace with a written update.
Reason: Tuesday lets weekend issues be triaged first and fits all time zones in the team. Written update was rejected because the meeting is mainly used for decisions, not status.
Decided by: Team lead after input (round at the meeting of 2026-02-23).
Status: Decided. Review: after 8 weeks.
```

Notice that the reason also says why the main alternative lost. That line is what prevents the debate from being reopened by someone who prefers the rejected option.

## Keeping it alive

- **Update within a day** of each meeting. Pull decisions from the minutes; the meeting-minutes-writer skill puts them at the top so this is quick.
- **Never delete or rewrite** an old entry. If a decision changes, add a new entry and mark the old one "Superseded by D-xxx". The history is the point.
- **Link both ways.** Minutes link to the log entry; the log links to the minutes.
- **Review dates are real.** At each review date the keeper raises the entry: keep, change or retire.
- **Point people to it.** When someone asks "why do we...?", answer with the entry ID. That habit is what makes others start using the log.

## Back-filling from old minutes

If the user wants to build a log from past material:

1. Collect the minutes and threads they want included.
2. Pull out only statements that were clearly agreed. Leave out proposals and discussion.
3. Where the reason was not recorded, write "Reason not recorded" instead of inferring one. An invented reason is worse than a blank, because people will trust it.
4. Mark each back-filled entry "back-filled from [source]" and ask the user to confirm the list with whoever made the decisions.

## Traps

- Logging every small choice. The log fills with noise and people stop reading it. Hold the agreed bar.
- Logging decisions with no owner. If nobody decided, it is a proposal, not a decision.
- Keeping the log private to one manager. Unless content is confidential, the people affected should be able to read it.
- Confidential decisions (pay, personal matters, legal issues) do not belong in a team-wide log. Ask the user where those are kept.

## Before changing shared records

If the log lives in a shared space, show the user the new or changed entries and get their OK before writing them. Do not mark a decision "Reversed" or "Superseded" without the decider's confirmation.
