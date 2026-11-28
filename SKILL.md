---
name: story-to-cartoon-script
description: Converts any story (short story, tale, fable, plot summary, idea) into a complete animated cartoon screenplay for children, with cast list, narrator lines, dialogue with emotion cues, sound effects, and voice/direction notes. Use when the user asks to turn a story into a cartoon script, voice-over script, audio drama, or animation screenplay.
---

# Story to Cartoon Script

Turn any source story into a complete, production-ready cartoon screenplay: narrator, character dialogue, sound effects, and directing notes, in one consistent format.

## When to use
- The user provides a story (or an idea) and wants a cartoon/animation script, audio drama, or voice-over script.
- The user wants the output to be usable by a voice actor, a TTS pipeline, or an animation team.

## Language rule
Write the entire script in the **same language as the user's story** (or the language they request). Keep section labels in that language too. Use the template in `TEMPLATE.md` and translate its labels naturally.

## Workflow

1. **Read the story fully.** Identify: setting, characters, the central desire/problem, the turning point, the resolution, and the moral.
2. **Adapt for the audience.** Default audience is children 4-9. Keep language simple, warm, and positive. Remove or soften graphic violence, scary content, and complex themes unless the user says otherwise.
3. **Build the cast.** For each character: name, age/type, personality in one line. Max about 6 main characters; merge minor ones into "villagers/others".
4. **Split into scenes.** 4-8 short scenes, each with a clear title. Typical arc:
   - Opening: place, characters, what the hero loves/wants
   - Problem: something goes wrong or is missing
   - Magic/turning point: the surprise, helper, or discovery
   - Climax: the reveal or key action
   - Happy ending: resolution plus a gentle moral
5. **Write each scene** using the line formats below. Alternate narrator and dialogue; never write more than 3 narrator sentences in a row without a character line or sound cue.
6. **Add sound effects** at the end of scenes (or inline when a sound is the action), concrete and producible ("oven fire crackling", not "nice sounds").
7. **Add the directing section**: a voice profile per character, suggested sound list, and a consistency note (character design, voices, lip-sync).
8. **Self-check** with the checklist below, then deliver.

## Line formats

- Narrator: 
  ```
  Narrator (optional tone):
  
  Text.
  ```
- Character: `Character Name - emotion/delivery cue:` then the line on the next line. Cue is short and in the script language (e.g. cheerful, sad, whispering, excited).
- Sound: `Sound effects:` followed by a comma-separated list on one line.
- Scene title: plain line on its own (optionally with an emoji-free heading).
- Separators: use `---` between the cast block, the story body, and the directing block.

## Style rules
- Short sentences. Spoken rhythm. Exclamations are allowed for children's tone but do not overuse.
- Every character must sound distinct (vocabulary, rhythm).
- Show feelings through lines and cues, not long descriptions.
- Include one clear, gentle moral stated by a character, not by an outside lecture.
- Keep names, places, and facts from the source story unless the user asks for changes. If you invent something (a new helper, a magic element), mention it in a one-line note after the script.
- Do not copy text from copyrighted works; adapt and retell in original wording.

## Output structure
Follow `TEMPLATE.md` exactly, in this order:
1. Title (+ one-line subtitle)
2. Characters
3. Scenes (opening to happy ending)
4. The End line
5. Voice and directing guide
6. Suggested sound effects list
7. Consistency note

## Quality checklist
- [ ] Same language as the story
- [ ] Cast list matches everyone who speaks
- [ ] Clear arc: problem, turning point, resolution, moral
- [ ] Every scene has at least one sound-effects line or cue
- [ ] Child-appropriate content
- [ ] Voice guide covers every speaking character
- [ ] No leftover placeholders like `[...]`

## If the story is too long or too short
- Long (chapters/novel): ask which part to adapt, or produce a condensed single-episode version and say what was left out.
- Very short (a sentence or idea): expand with a simple problem, a helper, and a resolution, and flag the additions.

## Output format
Deliver as Markdown text (and as a `.md` file if file tools are available). Offer follow-ups: shorter version, TTS-ready version (no cues/markdown), or a shot list for animation.
