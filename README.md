# ic-template-repo-new

aboynamedcrow's template repository for creating repos.

## rulesets

- prefer standard rulesets for repos

- prefer linear history

to import rulesets:

1. create repo using this template

2. navigate to new repo's settings tab

3. In the left sidebar under Code and automation, select Rules ➔ Rulesets.

4. Click the New ruleset dropdown menu and select Import a ruleset.

5. Upload the .github/default-ruleset.json file from your local workspace.

## agents and claude skills

- prefer symlinking .agents/skills in root to .claude/skills:

`ln -s ../.claude/skills .agents/skills`
