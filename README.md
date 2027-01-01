# Meeting Skills: 17 agent skills for running better meetings, from the agenda and facilitation to minutes, decisions and action items

**Meeting Skills is a free, open-source collection of 17 agent skills that help you run better meetings: decide whether to meet, write a meeting agenda, facilitate, take meeting minutes, log decisions and follow up on action items. Each skill is a SKILL.md file that teaches an AI agent the questions to ask, the order of work, the traps and the checks for one meeting task, from a daily standup or retrospective to a board meeting. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/meeting-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/meeting-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/meeting-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/meeting-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/meeting-skills --skill agenda-builder
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/meeting-skills
/plugin install meeting-skills@meeting-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [action-item-tracker](skills/action-item-tracker/SKILL.md) | Turns vague meeting tasks into action items that get done, each with a verb, one owner, an agreed due date and a clear finish line, then sets up an action item tracker and a follow-up routine so overdue items are raised before the next meeting. |
| [agenda-builder](skills/agenda-builder/SKILL.md) | Builds a meeting agenda where every item is a question with a lead, a time box, a type (decide, discuss or inform) and the pre-read people need, ordered so the hard items get fresh minds and the times add up to the slot. |
| [daily-standup-design](skills/daily-standup-design/SKILL.md) | Designs or fixes a daily standup meeting so it stays under fifteen minutes, focuses on stuck work and blockers rather than each person's diary, works across time zones, and moves problem solving to after the call or into a written async standup. |
| [decision-log-keeper](skills/decision-log-keeper/SKILL.md) | Sets up and maintains a decision log (decision register) that records what a team decided, when, by whom, why, which options were rejected and when to review it, so decisions stop being remade and new people can find the reasoning. |
| [decision-method-picker](skills/decision-method-picker/SKILL.md) | Picks how a group will make a specific decision before the meeting starts, choosing between one person deciding after input, consent, consensus, majority vote or delegation, with the decider named, a fallback if the group is stuck and how the result is recorded. |
| [difficult-meeting-moments](skills/difficult-meeting-moments/SKILL.md) | Gives a chair calm, specific words for the moments that derail meetings, such as one person dominating, a heated argument, a senior person overruling, side conversations, silence after a question, a topic hijack, interruptions or someone upset, plus a private follow-up afterwards. |
| [formal-meeting-procedure](skills/formal-meeting-procedure/SKILL.md) | Helps a secretary, chair or member prepare and record a formal board, committee, association or annual general meeting, covering notice, quorum, conflicts of interest, motions, voting, resolutions and approved minutes, always checked against the body's own governing documents and local law. |
| [hybrid-meeting-setup](skills/hybrid-meeting-setup/SKILL.md) | Sets up a hybrid meeting, with some people in a room and others joining remotely, so remote people can hear, see, speak and decide as easily as those in the room, covering room audio, echo, a shared screen, a remote champion, turn taking and a tech check. |
| [meeting-facilitation](skills/meeting-facilitation/SKILL.md) | Coaches a chair or facilitator through running a meeting live, from the opening minute to the close, with scripts for keeping time, drawing out quiet people, parking side topics, checking for real agreement and closing with clear actions. |
| [meeting-minutes-writer](skills/meeting-minutes-writer/SKILL.md) | Turns rough notes, a chat log, a meeting transcript or an automatic summary into clear meeting minutes that lead with decisions and action items, record who was present, attribute views only where that matters, flag anything unclear for the user to confirm and leave out side talk. |
| [meeting-need-check](skills/meeting-need-check/SKILL.md) | Decides whether a proposed meeting should happen at all, or whether a written update, a short call between two people, a shared document with comments or a decision by one owner would do the job faster, and trims the invite list. |
| [meeting-recap-message](skills/meeting-recap-message/SKILL.md) | Drafts the follow-up email or message sent after a meeting, to the team, a client or people who missed it, with decisions and actions first, the right detail for that reader, nothing internal for outside readers and a deadline for corrections. |
| [pre-read-writer](skills/pre-read-writer/SKILL.md) | Writes a short pre-read or decision memo for a meeting that has to decide something, with the question up front, a recommendation, the options compared on the same terms and the open questions, so the meeting spends its time deciding instead of explaining. |
| [project-kickoff-meeting](skills/project-kickoff-meeting/SKILL.md) | Plans the first meeting of a new project or client engagement so everyone leaves with the same goal, scope, out-of-scope list, roles, ways of working, risks and first milestones, plus a kickoff brief and a 60 minute kickoff agenda. |
| [recurring-meeting-audit](skills/recurring-meeting-audit/SKILL.md) | Audits a person's or team's recurring meetings to decide which to keep, shorten, hold less often, replace with a written update or end, using an inventory, the person-hours each costs per week and a short attendee survey. |
| [retrospective-facilitation](skills/retrospective-facilitation/SKILL.md) | Plans and runs a team retrospective that ends with one to three small, owned changes instead of a list of complaints, with a retro format chosen for the team's situation, ground rules that make it safe to speak, and a check on whether last time's changes happened. |
| [workshop-agenda-design](skills/workshop-agenda-design/SKILL.md) | Designs a half-day or full-day workshop, offsite or strategy day, working back from the outputs it must produce to a timed plan that mixes small-group work and whole-group decisions, with exercises, breaks, materials, energy dips and what to cut if time runs short. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I have a list of topics and a meeting tomorrow. Turn it into a proper agenda. | [agenda-builder](skills/agenda-builder/SKILL.md) |
| Here are my messy notes from the call. Can you write the minutes? | [meeting-minutes-writer](skills/meeting-minutes-writer/SKILL.md) |
| We agree on actions in every meeting and nobody does them. | [action-item-tracker](skills/action-item-tracker/SKILL.md) |
| Half my week is meetings. Which ones can I cut? | [recurring-meeting-audit](skills/recurring-meeting-audit/SKILL.md) |
| Our meetings always end with 'let's discuss it again next week'. | [decision-method-picker](skills/decision-method-picker/SKILL.md) |
| One person talks over everyone in our team meeting. What do I say? | [difficult-meeting-moments](skills/difficult-meeting-moments/SKILL.md) |

## Who it is for

For team leads, project managers, founders, committee secretaries and anyone who chairs or organises meetings, from a daily standup to a board meeting. You get skills that test whether a meeting is needed, turn topics into an agenda with owners and time boxes, prepare a pre-read, coach you through facilitation and tense moments, run retrospectives and workshops, write minutes and recaps from notes or transcripts, and keep decision logs and action trackers that people actually use. The skills draft messages and records for you to review; they never send invites, cancel meetings or message people without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the agenda-builder skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What should a meeting agenda include?

A one-sentence purpose, the outcomes wanted, and items written as questions, each with a type (decide, discuss or inform), a lead, a time box and any pre-read. Keep the first few minutes for an agenda check and the last few for reading back decisions and actions.

### What is the difference between meeting minutes and meeting notes?

Notes are an informal record for the team, usually decisions and actions with a little context. Minutes are a more formal record, often required for boards and committees, that list attendance, exact resolutions and how they were decided, and they are usually approved at the next meeting.

### How do I write action items that get done?

Give every action a concrete verb, one named owner, a due date the owner agreed to, and a clear description of what exists when it is finished. Track them in one list and follow up before the due date rather than at the next meeting.

### How do you run an effective meeting?

Start with one clear purpose and an agenda of questions with time boxes, say how decisions will be made before discussing them, and keep the last few minutes to read back decisions, owners and dates. Then send a short recap the same day.

### What is a quorum in a meeting?

A quorum is the minimum number or share of members who must be present for a formal meeting to make valid decisions. The figure is set by the body's own governing documents and sometimes by law, so check those rather than assuming a number.

### Is it legal to record a meeting?

It depends on where the participants are, because recording and consent laws differ by country and sometimes by region, and many organisations also have their own policy. Tell people before you record, and check the law and your policy if you are unsure.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/meeting-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
