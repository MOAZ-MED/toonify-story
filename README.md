# story-to-cartoon-script

An AI agent skill that turns **any story** into a complete cartoon screenplay: cast, narrator, dialogue with emotion cues, sound effects, and voice/directing notes.

The output format follows the example in [`examples/osama-and-the-moon.md`](examples/osama-and-the-moon.md) (Arabic).

## What's inside

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill: instructions the agent follows (with YAML front matter) |
| `TEMPLATE.md` | The exact output structure to fill in |
| `examples/osama-and-the-moon.md` | A full reference output |
| `LICENSE` | MIT |

## How to use

### With Claude (Skills)
1. Zip the folder `story-to-cartoon-script/` (it must contain `SKILL.md` at its root).
2. In Claude: Settings > Capabilities > Skills > Upload skill.
3. Ask: "Turn this story into a cartoon script" and paste your story.

### With Claude Code
Copy the folder to `~/.claude/skills/story-to-cartoon-script/` (or `.claude/skills/` in your project).

### With any other AI agent
Give the agent the contents of `SKILL.md` and `TEMPLATE.md` as instructions, then send the story.

## Example prompt

> Use the story-to-cartoon-script skill. Convert this story into a cartoon script for ages 5-8: <paste story>

## Output includes

- Title and subtitle
- Characters list
- 4-8 titled scenes (opening, problem, magic/turning point, reveal, happy ending)
- Narrator and character lines with emotion cues
- Sound effects per scene
- Voice and directing guide, suggested sound list, consistency note

## Customizing

- Change the target audience or age range in `SKILL.md` (Adapt for the audience).
- Change scene count or tone in the Workflow section.
- Add more examples under `examples/` to teach new styles.

## Credits

Created by **Moazball** and **Mixora TV**.

## License

MIT - Copyright (c) 2026 Moazball, Mixora TV
