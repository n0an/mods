<h1 align="center">Mods</h1>

<p align="center">
    <img src="https://img.shields.io/badge/Claude%20Code-mods-D97757.svg" alt="Claude Code mods" />
    <img src="https://img.shields.io/badge/license-MIT-lightgrey.svg" alt="MIT License" />
</p>

A collection of Claude Code mods.

A mod changes Claude Code's own interface: a pane beside the conversation, a button or a line above the prompt, a slash command. A skill is different: it changes what the agent knows. Mods run inside Claude Code and need no setup beyond installing them.

## Available Mods

### Working with replies

#### [pin](https://github.com/n0an/pin)

Keeps a long reply beside the conversation, cut into items, so you can work through it one point at a time.

- `/pin` copies Claude's last reply into a Pinned pane; `/pin 2` takes the one before it
- `/pin pick` lists every reply under the prompt that led to it, like `/rewind`, and pins the one you click
- Each list item, paragraph and table row is one item; headings become sections
- Click an item to put it into the prompt, or a heading to put in its whole section; used items are marked with `✓`
- Several pins stack as snapshots stamped with the time, project and branch; one list per session, back on `claude --resume`

#### [quote-reply](https://github.com/n0an/quote-reply)

Answers one specific part of a long reply.

- Select text in an answer, press **Reply** above the prompt or run `/reply`
- The selection lands in your draft as a Markdown quote, ready for your comment
- Quote several pieces in a row; each is added to what is already in the draft

### Session flow

#### [park](https://github.com/n0an/park)

Parks a thought that arrives too early, without derailing the agent.

- `/park <thought>` saves it to a Markdown file instead of the conversation; Claude keeps working
- Already typed it? End the line with ` /park` and the prompt is parked, never sent
- Click a thought in the Parked pane to put it back into the prompt; `/parked send` hands several to Claude at once
- A `💡 N parked` line above the prompt reminds you what is waiting; one list per session

#### [last-active](https://github.com/n0an/last-active)

Shows when a session was last used.

- One quiet line under the prompt with the date and time of the last message, yours or Claude's
- Survives `claude --resume`, so an old session tells you its age before you type anything
- Reads no files, runs no commands, sends nothing anywhere

## Installation

### All mods

At the prompt of a Claude Code session:

```
/plugin marketplace add n0an/mods
```

The marketplace registers as `n0an-mods`, so a single mod can be installed by id:

```
/plugin install pin@n0an-mods
/plugin install park@n0an-mods
/plugin install quote-reply@n0an-mods
/plugin install last-active@n0an-mods
```

### One mod from its own repo

```bash
claude plugin install pin --marketplace n0an/pin
```

Then start a new session, or run `/reload-plugins` in an open one.

Mods with panes and buttons need the fullscreen terminal for clicks: `"tui": "fullscreen"` in `~/.claude/settings.json`.

## See Also

- [skills](https://github.com/n0an/skills) - agent skills for Claude Code, Codex, Gemini, and Cursor

## Author

Anton Novoselov, https://github.com/n0an

## License

The project is available under the MIT license. See the [LICENSE](./LICENSE) file for more info.
