# meute-paseo-playbooks

[Paseo](https://paseo.sh) playbooks for delivering [Meute](https://github.com/bearyjd/meute) roadmap milestones.

| Playbook | Purpose |
| --- | --- |
| `meute-milestone` | Walks a roadmap target and its prerequisites one slice at a time until the target's acceptance checks pass on `main`. |
| `meute-slice` | Hidden. Builds, tests, reviews, and merges a single slice. Fanned out by `meute-milestone`. |

Roles (`reader`, `worker`, `adversarial-reviewer`) live in `playbooks/roles/`.

## Install

Paseo discovers playbooks from `<workspace>/.paseo/plugins/playbooks`. Clone this repo and link it into your Meute checkout:

```bash
git clone https://github.com/bearyjd/meute-paseo-playbooks.git
mkdir -p /path/to/meute/.paseo/plugins
ln -s /path/to/meute-paseo-playbooks/playbooks /path/to/meute/.paseo/plugins/playbooks
```

Then open Paseo Playbooks in the Meute workspace and choose **Deliver a Meute roadmap milestone**.

## Inputs

- `target`: roadmap milestone or slice ID, for example `3.1b`.
- `roadmap`: path, link, or pasted scope and acceptance criteria.
- `merge_authorized`: allow pushing, opening PRs, and merging approved slices after CI passes. Defaults to false.

The run walkthrough lives in Meute's `docs/MILESTONE-PLAYBOOK.md`.

## Requirements

The slice playbook runs Meute's own checks (`bash tests/test_meute.sh`, `python3 -m unittest discover tests`) and expects a `Meute test` CI workflow on PRs to `main`. The `adversarial-reviewer` role uses the `codex` provider.
