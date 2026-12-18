# Developer tools

These are curated references, not an installation manifest. Review each upstream project before using it.

| Tool | Category | Description | Source | Notes |
| --- | --- | --- | --- | --- |
| [mise](https://mise.jdx.dev/) | Tool and runtime manager | Declares developer tools, runtimes, environment variables, and tasks in a portable TOML configuration. | [jdx/mise](https://github.com/jdx/mise) | Selected for the initial environment config. Install mise separately, then review and run `mise install`. |
| [GitHub CLI](https://cli.github.com/) | Developer CLI | Cross-platform command-line interface for GitHub, including repositories, issues, and pull requests. | [cli/cli](https://github.com/cli/cli) | Pinned to `2.108.0` in the root `mise.toml`; its `gh skill` feature is currently in preview. |
| [chezmoi](https://www.chezmoi.io/) | Dotfiles manager | Manages dotfiles across different machines, with support for templates and machine-specific configuration. | [twpayne/chezmoi](https://github.com/twpayne/chezmoi) | Evaluated and deferred until this repository has concrete dotfiles to manage. |
