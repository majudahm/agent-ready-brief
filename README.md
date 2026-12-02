# Agent-ready brief

A free template for telling a coding agent what to build: why it matters, what users said, the rules it must not break, every side path and state, and acceptance criteria it can check one by one.

Coding agents are fast at building and bad at guessing. A one-line prompt leaves them to invent who it's for, what happens when things go wrong, and when it's done. This template makes you answer those questions first, in a format agents follow well.

## What's in here

- [`brief-template.md`](brief-template.md): the empty template, with a note in each section.
- [`examples/rebook-a-free-slot.md`](examples/rebook-a-free-slot.md): a filled-in brief for a small booking feature.
- [`skills/agent-ready-brief/`](skills/agent-ready-brief/): a Claude Code skill that interviews you and writes the brief, or builds from one, criterion by criterion.

## Use it

**By hand:** copy `brief-template.md`, fill it in, and give it to your agent:

```bash
claude "Build this: $(cat briefs/2.1-rebook.md)"
```

**With Claude Code:** copy the skill into your project or your user skills:

```bash
cp -r skills/agent-ready-brief ~/.claude/skills/
```

Then ask Claude to "write a brief for …" or "build from briefs/2.1-rebook.md".

## The rules behind it

1. **One brief per story.** Small enough to build and check in a day.
2. **Quotes over opinions.** The agent never meets your users; their words are the closest it gets.
3. **Side paths are the spec.** The happy path is easy. Slots get taken, networks drop, people change their mind.
4. **Every screen, every state.** Default, loading, empty, error, done.
5. **Criteria you can check.** If you can't test it, the agent can't either.
6. **Open questions stay open.** The agent asks; it doesn't decide.

## Feedback

I'm Manu, a product owner building this into a Mac app, [MakeKit](https://makekit.studio), which writes these briefs from your research, journeys and screens. The template is free either way. If you improve it, open an issue or a pull request; I'd love to see what you change.

## License

MIT
