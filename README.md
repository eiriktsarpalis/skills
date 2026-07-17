# skills

Personal repository for storing [GitHub Copilot coding agent](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent) skills.

## What are skills?

Skills are custom instructions that extend the capabilities of GitHub Copilot's coding agent. They are stored as Markdown files in the `.github/agents/` directory and referenced by name when assigning tasks to Copilot.

## Repository structure

```
.github/
  agents/         # Skill definition files (.md)
  workflows/
    copilot-setup-steps.yml   # Preinstalls tools in Copilot's environment
```

## Adding a new skill

1. Create a new Markdown file in `.github/agents/`, e.g. `.github/agents/my-skill.md`.
2. Describe the skill's purpose, constraints, and any step-by-step instructions.
3. Reference the skill by its filename (without the `.md` extension) when assigning tasks to Copilot.

For more information see the [GitHub Copilot coding agent documentation](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent).