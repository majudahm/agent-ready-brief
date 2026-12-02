---
name: agent-ready-brief
description: Write an agent-ready brief for one story (why, what people said, principles, flow, side paths, states, acceptance criteria) before any code is written, or build from an existing brief one acceptance criterion at a time. Use when the user wants to plan a feature, write a spec, PRD or user story for a coding agent, or says "brief", "write the brief", or "build from the brief".
---

# Agent-ready brief

A brief is the thinking a coding agent can't do for you: who this is for, what they said, what must not break, and every path that isn't the happy one. The template is `brief-template.md` in this skill's folder; a filled example is `example-rebook-a-free-slot.md`. Follow the template's sections and order.

## Writing a brief

1. Ask the user what they want to build and for whom, in their own words. If they have research (interview notes, tickets, survey answers), ask for it.
2. Ask only for what's missing, one short question at a time: the problem, who it's for, the goal, the principles it must follow, what's out of scope.
3. Work out the flow, then go looking for side paths: what if it's taken, empty, slow, offline, cancelled halfway, or done twice? Suggest them; the user decides.
4. List every screen in every state: default, loading, empty, error, done.
5. Write the acceptance criteria as numbered "Given / when / then" lines, each checkable on its own.
6. Put anything undecided under "Open questions". Never decide it yourself.
7. Save the brief as `briefs/<id>-<short-name>.md` (or where the user keeps them) and show it.

Keep it short. One brief per story; if it grows past about two pages, suggest splitting it.

## Building from a brief

1. Read the whole brief first. If an open question blocks the work, ask before writing code.
2. Build one acceptance criterion at a time, in order. After each, say how you checked it (a test, a run, a screenshot).
3. Build every side path and state in the brief, not only the happy path.
4. When done, check the work against the brief's principles and list any you couldn't meet.
5. Don't add anything the brief marks as out of scope.

---

Made by Manu, who builds [MakeKit](https://makekit.studio): a Mac app that writes briefs like this from your user research, journeys and screens.
