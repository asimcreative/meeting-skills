---
name: meeting-minutes-writer
description: Turns rough notes, a chat log, a meeting transcript or an automatic summary into clear meeting minutes that lead with decisions and action items, record who was present, attribute views only where that matters, flag anything unclear for the user to confirm and leave out side talk. Use when someone says "write the minutes", "summarise this meeting", "turn my notes into minutes", asks for a "meeting minutes template" or "meeting notes from this transcript", or pastes raw notes after a call.
license: MIT
---

# Meeting Minutes Writer

Minutes exist so that people who were there agree on what happened, and people who were not there can act on it. Nobody needs a transcript. They need the decisions, the actions and enough of the reasoning to trust them. This skill turns raw material into that record without adding anything that was not said.

## Ask before writing

- What kind of meeting was it? An internal team call, a client meeting, a formal board or committee meeting? Formal bodies often have required content and approval steps; see the formal-meeting-procedure skill.
- Who will read the minutes? Attendees only, a wider team, a client, regulators?
- Is there a house format the user must follow?
- Should views be attributed by name, or kept to "the group discussed"? Some teams prefer non-attributed notes so people speak freely.
- If the source is a recording or transcript: did attendees know the meeting was recorded? Rules on recording consent differ by country and sometimes by region, so if the user is unsure, tell them to check the law where participants are and their organisation's policy. Do not process a recording the user says was made without people's knowledge.

## Order of work

1. Read the whole source once without writing. Mark every place where something was decided, assigned or left open.
2. List the decisions. For each, find the exact wording that was agreed, if there was one.
3. List the actions with owner and due date. If the source has no owner or date, write "Owner: not agreed" rather than guessing.
4. For each agenda item, write two to four sentences on the key points that led to the decision or explain why there was none.
5. Collect open questions and parked topics.
6. Mark every point you are not sure of with "[check]" for the user to confirm.

## Template

```text
[Meeting name], [date], [time and time zone]
Present: [names]   Apologies: [names]   Notes: [name]

DECISIONS
1. [Decision in one sentence.] Decided by: [name or method]. Reason: [one line].

ACTIONS
| Action | Owner | Due | Notes |
| [Verb-first action] | [one name] | [date] | [link or detail] |

DISCUSSION
Item 1: [agenda question]
- [Key point or options considered]
- [Outcome: decision 1, or "no decision, because..."]

OPEN QUESTIONS AND PARKED TOPICS
- [Question], owner: [name], next step: [what]

Next meeting: [date] or "none planned"
```

Decisions and actions go first because that is what most readers came for. Discussion goes after, for those who want the reasoning.

## Working from a transcript

Transcripts are long, repetitive and often wrong on names, numbers and technical terms.

- Do not trust automatic speaker labels. Check them against the attendee list and flag doubtful ones.
- Treat every number, date and amount in a transcript as "[check]" unless it was repeated or confirmed in the conversation.
- People often say "I'll look into it". That is not an action unless someone agreed a deliverable and a date. Note it under open questions instead.
- A suggestion that nobody responded to is not a decision.
- Leave out small talk, jokes, personal remarks and anything said in confidence or "off the record".
- Automatic summaries from meeting tools need the same care as transcripts. They can merge two points, drop a condition ("if legal agrees") or turn a suggestion into a decision. Check every decision and owner against the notes or with the user.
- Transcripts often hold personal details, health remarks or client data. Use the transcript only for these minutes, and do not copy it into other files or tools the user did not ask for.

## Writing style

- Past tense, neutral tone. "The team agreed to..." not "We finally got there and agreed...".
- Report what was decided, not who argued hardest.
- Short sentences, one point per bullet.
- Use names for owners and deciders. Use names for views only if the user asked for attribution, or if a view matters to the record (for example, a formal objection).
- Never add facts, reasons or numbers that were not in the source. If the reason for a decision was not stated, write "Reason not recorded".

## Final checks

- Every decision has a decider or method.
- Every action has a verb, one owner and a date, or is clearly marked as missing them.
- No "[check]" marks remain unless you hand them to the user as questions.
- Names are spelled the same way throughout.
- The minutes could be read by someone who missed the meeting and they would know what to do.

## Sending

Return the minutes to the user with a short list of the points you flagged. Do not send them to attendees, post them in a channel or file them in a shared system until the user has read them and said yes. For formal minutes, remind the user that they usually become official only once approved at the next meeting. The meeting-recap-message skill writes the covering message if they want one.
