---
name: meeting-recap-message
description: Drafts the follow-up email or message sent after a meeting, to the team, a client or people who missed it, with decisions and actions first, the right detail for that reader, nothing internal for outside readers and a deadline for corrections. Use when someone asks for a "follow-up email after a meeting", a "meeting recap email" or "meeting summary email", wants to "send notes to people who missed it" or a "recap for the client", or needs to confirm in writing what was agreed.
license: MIT
---

# Meeting Follow-Up Email and Recap

The recap is the meeting's output for most people who will ever hear about it. A good one takes a minute to read and leaves no doubt about what was agreed. With a client or a partner, it is also the written record both sides can point to later, so wording matters.

## Who is it for?

Ask the user which reader the message is for. Each needs something different.

| Reader | They need | Leave out |
| --- | --- | --- |
| Attendees | Decisions and their own actions, in writing, to confirm | The discussion they sat through |
| People who missed it | Decisions, what affects them, where the full notes are | Who said what |
| A client or partner | What both sides agreed, their actions and yours, next date | Internal debate, internal names, pricing talk not meant for them |
| A manager or sponsor | Outcome, risks, anything they must decide or unblock | Detail; link it instead |

If the user wants one message for mixed readers, suggest two messages. A client recap that includes internal notes is a common and costly mistake.

## Inputs

- The minutes or notes. If none exist yet, use the meeting-minutes-writer skill first.
- The reader and their relationship to the user.
- Anything agreed verbally that must be confirmed in writing, such as scope, dates or prices. Ask the user to state these exactly. Do not take them from memory or rough notes without confirming.
- Anything that must not go to this reader.

## Structure

```text
Subject: [Meeting name] [date]: decisions and next steps

Hi [names],

Thanks for today. Here is what we agreed.

Decisions
- [Decision 1]
- [Decision 2]

Next steps
- [Owner]: [action] by [date]
- [Owner]: [action] by [date]

Open
- [Question still to answer], [who is finding out] by [date]

Next meeting: [date and time], or "we will set one when X is ready".

If I have missed or misstated anything, please reply by [day] and I will correct it.
Full notes: [link]

[Sign-off]
```

The correction line is not politeness. With external parties, it gives both sides a fair chance to fix the record now rather than dispute it later.

## Tone and wording

- Lead with decisions. Nobody wants a paragraph of thanks before the content.
- Use the same words that were agreed. If the meeting agreed "a draft by the 10th", do not write "the final version by the 10th".
- Put the reader's own actions where they cannot be missed. For a client, list their actions separately from yours.
- Write dates in a form that cannot be misread across countries, such as "Tuesday 10 March" rather than "3/10".
- Keep it short. If it needs scrolling, link the full notes and trim.
- For a sensitive meeting (bad news, conflict, a complaint), keep to facts and agreed steps. Leave out judgement about who was at fault.

## Timing

Send the recap the same day, while memories agree. Waiting a few days lets people remember different versions. If the minutes will take longer, send a short decisions-and-actions note now and the full notes later.

## Checks before handing over

- Every decision and action in the recap appears in the notes. Nothing new has crept in.
- Owners and dates match what was agreed.
- Nothing internal, confidential or personal is included for an outside reader.
- Recipients are right: everyone who needs it, nobody who should not see it.

## Sending

Give the user the draft and the suggested recipient list. Do not send, schedule or post it until they have read it and said yes. If the user asks you to send it, confirm the recipients once more, since a wrong address on a client recap cannot be taken back.
