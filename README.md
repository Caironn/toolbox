# Personal Developer Toolbox

A curated, version-controlled home for developer tools, reusable Agent Skills, and the small set of configuration needed to rebuild a development environment. The guiding principle is to assemble maintained solutions, not replace them with custom package managers or installers.

## Start here

- [Bootstrap a machine](docs/bootstrap.md) with the current minimal setup.
- Browse [developer tools](collections/tools.md) and [Agent Skills](collections/skills.md).
- Review the pinned [mise configuration](mise.toml) before installing anything.

## What's here

| Area | Purpose |
| --- | --- |
| `collections/` | Human-reviewed links to useful external projects; entries do not install anything. |
| `mise.toml` | A small, reproducible starter tool set managed by mise. |
| `docs/` | Safe, manual setup instructions and remaining steps. |

The initial environment pins GitHub CLI to `2.108.0` through mise's GitHub-release backend. mise manages developer tools and runtimes; GitHub CLI provides GitHub workflows and the `gh skill` commands. `gh skill` is currently in preview, so inspect its documentation and installed skills before relying on it. Dotfile management with chezmoi is a good later addition once there are actual dotfiles to manage.

This repository does not automatically install every collection entry, apply dotfiles, authenticate GitHub CLI, or install skills. There are no profiles or custom bootstrap scripts yet; add them only when distinct needs justify them.

## Add a resource

Add a short entry to the relevant collection with its name, category, purpose, original source URL, and any useful installation notes. Prefer linking to an upstream project over copying its files. Check that the source is maintained and review its license and security implications before adopting it.

## Add a custom skill

When a repeatable workflow is worth sharing, create a skill folder with a `SKILL.md` that follows the [Agent Skills specification](https://agentskills.io/specification). At minimum, the file needs `name` and `description` metadata. Add scripts or reference material only when the skill needs them. Keep third-party skills at their original source and use an established installer such as `gh skill` rather than maintaining copied versions here.

## Security and reuse

Never commit credentials, tokens, private keys, or real `.env` files. Review a skill's instructions and bundled files before installing it; pin a reviewed release or commit when reproducibility matters. This repository does not include a license yet, so no additional license for reuse is granted; third-party resources remain subject to their own terms.

## Contributing

Keep additions focused, documented, and independently useful. See [CONTRIBUTING.md](CONTRIBUTING.md) for collection and configuration conventions.
