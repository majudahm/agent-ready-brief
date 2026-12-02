# Brief: [ID] [Short name of the story]

<!-- One brief per story: one thing a person can do, small enough to build and check in a day.
     Fill in what you know. Leave a section empty rather than guess; empty sections become questions. -->

## Why

- **Problem:** [What goes wrong for people today, in one or two sentences.]
- **For:** [Who this is for, and the situation they're in when they need it.]
- **Goal:** [The outcome that tells you it worked, ideally measurable.]

## What people said

<!-- Quotes from interviews, tickets or surveys. The agent never sees your users; this is the closest it gets. -->

- "[Quote]" ([source, e.g. interview 3])
- "[Quote]" ([source])

## Principles that apply

<!-- Your product's rules that this story must not break. The agent checks its work against these. -->

1. [Principle, e.g. "Never lose a patient's slot without offering another."]
2. [Principle]

## Scope

- **In:** [What this story covers.]
- **Out:** [What it deliberately doesn't. Say it, or the agent will build it.]

## The flow

<!-- The happy path, step by step, from where the person starts to where they end up. -->

1. [Where they start, e.g. "From the appointment detail screen"]
2. [Step]
3. [Where they end up]

## Side paths

<!-- Everything that isn't the happy path. This is where agents guess most, and guess wrong. -->

| When | What happens |
|---|---|
| [e.g. The slot was taken meanwhile] | [e.g. Show the next three free slots; keep the old appointment until they pick one.] |
| [e.g. No network] | [What the person sees and can do.] |
| [e.g. They change their mind] | [How they get back, and what's kept.] |

## States

<!-- Every screen in the flow, in every state. -->

| Screen | Default | Loading | Empty | Error | Done |
|---|---|---|---|---|---|
| [Screen name] | [What's shown] | [ ] | [ ] | [ ] | [ ] |

## Acceptance criteria

<!-- Numbered, each one checkable on its own. The agent builds and checks them one at a time. -->

1. **Given** [situation], **when** [action], **then** [result someone can see or test].
2. **Given** [ ], **when** [ ], **then** [ ].

## Open questions

- [Anything not decided yet. The agent must ask, not decide.]

## Notes for the agent

- Build one acceptance criterion at a time. After each one, say how you checked it.
- If something here is unclear or missing, stop and ask. Don't fill gaps with assumptions.
- Check the finished work against the principles above, and list any you couldn't meet.
- [Stack, files or components to use or avoid.]
