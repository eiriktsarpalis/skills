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
      scripts/
    csharp-modernize/
      SKILL.md
      references/
    park/
      SKILL.md
      evals/
  workflows/
    copilot-setup-steps.yml
```

## Parking prompts

Use `/park` during planning, implementation, or autopilot to save a prompt without interrupting the current work:

```text
/park Add a regression test for this case.
```

The skill saves the prompt verbatim in session artifacts, with relevant context such as the selected code when available, and brief relevance/priority notes. It acknowledges capture and resumes the current work.

At relevant work boundaries and before wrapping up, the agent takes up queued prompts normally in its current workflow. An autopilot can execute a deferred request using the captured context. A bare `/park` shows the queue. The active agent handles the queue; there is no background scheduler.

## Adding a new skill

1. Create `.github/skills/<skill-name>/SKILL.md`.
2. Define the skill's `name` and `description` in YAML frontmatter.
3. Add detailed instructions to `SKILL.md` and place optional supporting files under the same skill directory.

For more information, see [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).