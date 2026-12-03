# Zeal Skills

Central library of agent skills shared across Zeal projects. Skills here are
**not** auto-loaded by OpenCode: a project opts in through its own
`skills.json` manifest, and a small sync script materializes the skill into
that project.

## Layout

```
<skill-id>/
  SKILL.md          # required: frontmatter (name, description) + instructions
  references/       # optional: files the skill points to
  scripts/          # optional: helpers the skill runs
```

The directory name is the skill ID. Keep IDs lowercase kebab-case.

## Use a skill in a project

Add a manifest entry (committed) in the project:

```jsonc
// .opencode/skills.json
{
  "skills": {
    "humanizer": {
      "source": "git@github.com:ZealHaven/Zeal-Skills.git",
      "path": "humanizer",
      "ref": "main"
    }
  }
}
```

Then materialize it locally (the destination is git-ignored):

```sh
node scripts/skills.mjs        # or: npm run skills
```

## External skills

Anything with a git URL or a local path works the same way, e.g. a skill from another repo:

```jsonc
{
  "skills": {
    "pdf": {
      "source": "https://github.com/anthropics/skills.git",
      "path": "document-skills/pdf",
      "ref": "main"
    }
  }
}
```
