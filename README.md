# Krkn Config Skill

Create minimal Krkn configs from plain-language Kubernetes or OpenShift chaos scenario requests. The skill uses live upstream templates and, when a cluster context is provided, read-only discovery to resolve target selectors.

By default, generated files go under `runs/<scenario-slug>/` in the target Krkn repository. The skill also gives the exact `run_kraken.py --config ...` command and working directory.

## Install with skills.sh

From the repository where you want to install the skill, run:

```sh
npx skills add ddjain/krkn-config-skill --skill krkn-config-skill
```

To target Codex explicitly, add `--agent codex`:

```sh
npx skills add ddjain/krkn-config-skill --skill krkn-config-skill --agent codex
```
