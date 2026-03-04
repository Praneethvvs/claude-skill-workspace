# Claude Skill Workspace

A collection of Claude Code skills for accelerating infrastructure and software development workflows.

## What are Claude Skills?

Claude Code skills are structured prompt files (`.claude/skills/<skill-name>/SKILL.md`) that give Claude deep, opinionated context for a specific domain. Instead of re-explaining your conventions on every session, skills encode your standards, rules, and workflows once — and Claude follows them automatically.

Skills live in `.claude/skills/` and are invoked with a slash command:

```
/tf-snap rg-my-resource-group
```

## Skills

| Skill | Description | Invoke |
|---|---|---|
| [tf-snap](.claude/skills/tf-snap/) | Scan a cloud resource group (Azure/AWS) as a blueprint and generate production-ready Terraform IaC with CI/CD, state backend, credentials, and repo setup | `/tf-snap <resource-group>` |

## How to Use

1. Clone this repo into your Claude Code workspace directory
2. Open the workspace in Claude Code — skills are auto-discovered from `.claude/skills/`
3. Invoke any skill with its slash command

## Structure

```
.claude/
  skills/
    tf-snap/
      SKILL.md          ← skill entrypoint (loaded on invocation)
      README.md         ← human-readable overview
      CHANGELOG.md      ← version history
      CONTRIBUTING.md   ← how to extend
      azure/            ← Azure resource mappings + HCL templates
      aws/              ← AWS resource mappings + HCL templates
      azurepipelines/   ← Azure DevOps pipeline templates + debugging
      githubactions/    ← GitHub Actions workflow templates
      codepipeline/     ← AWS CodePipeline + CodeBuild templates
```
