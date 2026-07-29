# skills

Personal repository for [GitHub Copilot agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).

## What are skills?

Skills are reusable instructions that extend GitHub Copilot with task-specific workflows and supporting resources. Each skill is stored in its own `.github/skills/<skill-name>/` directory with a required `SKILL.md` file.

## Repository structure

```text
.github/
  skills/
    address-pr-feedback/
      SKILL.md
      references/
      scripts/
    csharp-modernize/
      SKILL.md
      references/
  workflows/
    copilot-setup-steps.yml
```

## Adding a new skill

1. Create `.github/skills/<skill-name>/SKILL.md`.
2. Define the skill's `name` and `description` in YAML frontmatter.
3. Add detailed instructions to `SKILL.md` and place optional supporting files under the same skill directory.

For more information, see [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).