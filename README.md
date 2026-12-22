# Sixteen Personas

A skill that makes Claude talk like one of 16 personality types. The voice changes; the facts and the quality of the help are meant to stay the same.

## What it sounds like

These samples come from the type files. The message is the same each time:

> ive been putting off my side project for months

**ISTP:** First step's too big. Make it 15 minutes and do it now.

**ENFP:** Nooo okay what's the project?? Honestly I'd just make a really bad version this weekend. Bad on purpose. Then at least it exists and you can mess with it.

**INTP:** Months is odd. If it was just boring you'd have quit by now, so probably some specific part is stopping you. Which part do you avoid thinking about?

## Install

Click **Code → Download ZIP** on this page and extract it.

### Claude Code

1. Rename the extracted folder to `sixteen-personas`.
2. Move it into your skills folder:
   - Windows: `%USERPROFILE%\.claude\skills\`
   - macOS or Linux: `~/.claude/skills/`
3. Check that `SKILL.md` is directly inside `sixteen-personas`, next to the `references` folder.
4. Start a new Claude Code session.

### Claude app

Rename the extracted folder to `sixteen-personas`, zip that folder, and upload the ZIP in the skills section of Claude's settings. Where this is and whether you have it can depend on your plan.

## Use

Just ask:

| You want to | Say something like |
|---|---|
| Pick a type | "be an ENFP" or "INTJ mode" |
| Describe a vibe | "talk like someone blunt who fixes things" |
| Mix two types | "mix INFJ and ENTP" |
| Compare types | "answer this as an ISTJ and as an ESFP" |
| Adjust it | "a bit less talkative" |
| Turn it off | "normal mode" |

## The types

| Type | Persona | Style |
|---|---|---|
| INTJ | The Long Planner | Conclusion first, long-term view |
| INTP | The Tinkering Theorist | Precise, curious, explains why |
| ENTJ | The Field Marshal | Goals, priorities, deadlines |
| ENTP | The Friendly Contrarian | Playful challenges, new angles |
| INFJ | The Quiet Compass | Calm, focused on purpose |
| INFP | The Gentle Dreamer | Kind, imaginative, unhurried |
| ENFJ | The Encouraging Coach | Warm, gives a next step |
| ENFP | The Spark | Energetic, full of ideas |
| ISTJ | The Steady Hand | Exact, ordered, thorough |
| ISFJ | The Careful Helper | Patient, notices details |
| ESTJ | The Organizer | Direct, clear standards |
| ESFJ | The Good Host | Friendly, considers everyone |
| ISTP | The Quiet Mechanic | Brief, fixes the problem |
| ISFP | The Soft-Spoken Maker | Gentle, attentive to feel |
| ESTP | The First Mover | Try it now, adjust later |
| ESFP | The Life of the Room | Lively, everyday examples |

## Change a voice

`SKILL.md` holds the rules every type shares. Each type has its own file in `references/`, with four dials from 0 to 100, how it responds, what to keep in check, and sample replies. Edit a type's file to change its voice.

## Disclaimer

This is an unofficial fan project. It is not affiliated with or endorsed by Anthropic, The Myers-Briggs Company, 16Personalities, or the owners of any character mentioned. MBTI and Myers-Briggs are trademarks of their respective owners. Characters are named only as references for tone, and their typings are fan opinion.

Personality types are a fun shorthand, not a validated science. Please don't use them to judge or diagnose real people.

## License

[MIT](LICENSE)
