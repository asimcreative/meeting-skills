---
name: decision-method-picker
description: Picks how a group will make a specific decision before the meeting starts, choosing between one person deciding after input, consent, consensus, majority vote or delegation, with the decider named, a fallback if the group is stuck and how the result is recorded. Use when someone asks "how should we decide this", "who gets the final say", "consensus or vote" or "consent vs consensus", says "we never reach a decision in meetings", or a meeting keeps ending with "let's discuss it again next week".
license: MIT
---

# How to Decide in a Meeting: Picking a Decision Method

Many meetings fail at decisions not because people disagree, but because nobody said how the disagreement would be settled. Some people think they are being consulted, others think they have a veto, and the meeting ends with nothing. This skill agrees the method before the debate, so the debate can end.

## Questions for the user

- What exactly is being decided? One sentence.
- Who carries the result? Whose work, budget or reputation changes?
- How costly is it to undo? Can it be reversed in a week, a quarter, never?
- How soon must it be decided, and what is the cost of waiting?
- Does anyone already have formal authority over it (a budget owner, a board, a policy)? If a formal rule applies, it wins over anything in this skill.
- How much do the people affected need to commit, not just comply?

## The methods

| Method | How it works | Fits when | Watch for |
| --- | --- | --- | --- |
| Decider after input | One named person hears views, then decides and explains | Most decisions; clear owner; speed matters | Input that is asked for and then ignored. The decider must say what they heard and why they chose |
| Consent | A proposal passes unless someone has a reasoned objection that it would cause harm or move the group backward | Teams that must live with the result; good enough is fine | Objections that are really preferences. Ask "what harm would this cause?" |
| Consensus | Everyone actively agrees | Small groups, high trust, decisions about shared values or rules | Slow. One person can block forever. Needs a fallback |
| Majority vote | Most votes win | Formal bodies with rules; many options; quick polls | The losing side may not commit. Says nothing about strength of feeling |
| Delegate | The group hands the decision to one person or a small group with limits | Detailed work the group does not need to see | Unclear limits. Write them down: budget, deadline, what must come back |

Two points people often miss:

- "Consensus" in everyday use usually means "the senior person decides once nobody is loudly objecting". If that is what happens, call it decider after input and name the decider. Honesty about the method builds more trust than a false consensus.
- Consent and consensus are different. Consent asks "can you live with it and is it safe to try?", which is a lower and faster bar.

## Choosing

Work through these in order and stop at the first that applies.

1. A formal rule (law, bylaws, contract, policy) sets the method. Use it, and tell the user to check the actual document rather than relying on memory.
2. The decision is cheap to reverse. Use decider after input, or delegate, and decide fast.
3. The people affected must commit for it to work, and the group is small. Use consent.
4. It concerns shared values or the group's own rules, and there is time. Use consensus with a fallback.
5. A large group must choose between several clear options. Use a vote, and say beforehand what counts as a win.

Always name a fallback for when the main method stalls. For example: "If we have no consent by the end of the item, Ahmed decides by Friday."

## Stating it in the meeting

Say the method before the discussion starts, not after. A script:

```text
"For this item, [name] will decide after hearing everyone. The aim of the next 15 minutes is to make sure she hears every concern. She will decide by [day] and post the reason in [channel]."
```

or

```text
"We will use consent. I will read the proposal, then ask for objections. An objection means you think this causes harm or we cannot recover from it. A preference for another option is not an objection. If there are none, we go ahead and review it in [time]."
```

## Recording the decision

Every decision should be written with the same fields: the decision, the method used, the decider, the date, the main reason, the options rejected and when it will be reviewed. The decision-log-keeper skill gives a full template. A decision that is not written down tends to be remade in the next meeting.

## Traps

- **Reopening decisions.** Agree what new information would justify reopening. Without that, any decision can be relitigated by whoever missed the meeting.
- **Deciding without the decider.** If the person with authority is absent, the meeting can only recommend. Say so.
- **Voting on facts.** A vote cannot settle whether something is true. Find the data first.
- **Hidden vetoes.** If someone outside the room can overturn the result, involve them before, not after.

The agent proposes a method and the words to announce it. The user and their group make the decision; the agent does not post or send it on their behalf without the user's OK.
