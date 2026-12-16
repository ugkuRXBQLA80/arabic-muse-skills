# Arabic Muse Skills

[العربية](README.md)

Open-source Arabic skills for AI agents, written from scratch to help models work in Arabic professionally: game localization, content writing, text and RTL review, summarization, and task management.

Each skill is a standalone `SKILL.md` file with a clear structure: a description of when to use it, workflow steps, quality rules, and practical examples. The skills are designed to be copied into any environment that supports Markdown agent skills.

## Available skills

| Skill | Description |
|---|---|
| [Arabic game localization](skills/arabic-game-localization/SKILL.md) | Localize game UI and dialogue into natural Arabic while preserving variables, terminology, and RTL direction |
| [Arabic content writing](skills/arabic-content-writing/SKILL.md) | Write natural Arabic content in different dialects and styles for multiple platforms |
| [Arabic text & RTL review](skills/arabic-rtl-review/SKILL.md) | Proofread Arabic and check direction, punctuation, and number issues in Arabic text |
| [Arabic summarization](skills/arabic-summarization/SKILL.md) | Summarize long Arabic text at multiple levels of detail while preserving the facts |
| [Arabic task management](skills/arabic-task-management/SKILL.md) | Turn free-form Arabic requests into organized tasks with priorities, deadlines, and follow-up |

## Installation

Copy the skill folder you need into your environment's skills folder:

```bash
git clone https://github.com/ugkuRXBQLA80/arabic-muse-skills.git
cp -r arabic-muse-skills/skills/arabic-game-localization ~/.muse/skills/
```

Or copy all skills at once:

```bash
cp -r arabic-muse-skills/skills/* ~/.muse/skills/
```

Adjust the path to your agent environment. The skills need no dependencies or API keys; they are Markdown only.

## Usage

After installation, your agent picks the right skill automatically from its description, or you can ask for it explicitly:

- "Localize this game's UI strings and keep the variables intact"
- "Write a Saudi-dialect post about our product launch"
- "Review this Arabic text and check direction and number issues"
- "Summarize this report in five points"
- "Turn these messages into a prioritized task list"

## Project principles

- **Natural Arabic first:** no literal translation; text should read as if originally written in Arabic.
- **Preserve the data:** variables, links, numbers, and names are not changed without a warning.
- **Examples before theory:** every rule comes with an example showing right and wrong.
- **Lightweight and portable:** Markdown only, no scripts or dependencies.

## Contributing

Contributions are welcome: new Arabic skills, better examples, or language fixes. See the [contributing guide](CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under [MIT](LICENSE) — you may use, modify, and distribute it freely with the copyright notice preserved.
