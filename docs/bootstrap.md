# Bootstrap a machine

This guide is intentionally explicit: it installs only the tools declared in `mise.toml` and leaves authentication, dotfiles, and skill selection to you.

## 1. Install prerequisites

Install Git and [mise](https://mise.jdx.dev/installing-mise.html) using the instructions for your operating system and a package manager you trust. Do not pipe an unreviewed remote script into a shell.

## 2. Install the declared tool

From the repository root, review `mise.toml`, then run:

```sh
mise install
mise exec -- gh --version
```

The current configuration installs GitHub CLI `2.108.0` from its GitHub release. The mise GitHub backend selects a release asset for the current platform and verifies published digests; see the [backend documentation](https://mise.jdx.dev/dev-tools/backends/github.html). This does not sign you in to GitHub or install other collection entries.

## 3. Optionally install an Agent Skill

GitHub CLI `gh skill` is a preview feature (available in GitHub CLI `2.90.0` and later). Review the source and skill contents first:

```sh
mise exec -- gh skill preview cli/cli gh@v2.108.0
```

If you decide to use it, install the pinned skill for the agent you use. For GitHub Copilot at user scope:

```sh
mise exec -- gh skill install cli/cli gh --pin v2.108.0 --agent github-copilot --scope user
```

Replace `github-copilot` with another supported `--agent` value if appropriate. `gh skill` also provides `list` and `update`; review update output and any changed skill files before relying on them. A skill can contain scripts and other resources, so previewing and inspecting the source is part of the trust decision.

## 4. Finish setup manually

- Enable mise shell integration if you want its tools available automatically in your shell; otherwise use `mise exec -- <command>` from this repository.
- Sign in with `mise exec -- gh auth login` only if you need authenticated GitHub operations. Credentials are managed by GitHub CLI outside this repository.
- Decide which skills and tools you actually need; collection entries are references, not a bulk-install list.
- Add dotfile management or environment profiles only when you have specific files or distinct setups to support.

The bootstrap process is safe to rerun: `mise install` reconciles the declared tool version in mise's managed tool directory; it does not apply dotfiles or change shell configuration.

## Optional: Streamlit agent skill

This toolbox does not install Streamlit as a base tool. If you build a Streamlit app, use that app's isolated Python environment and run:

```sh
python -m pip install --upgrade streamlit
streamlit skills
```

The CLI installs the `developing-with-streamlit` skill bundled with the installed Streamlit release. Verified here with Streamlit `1.68.0`; its source is [the matching version in Streamlit's repository](https://github.com/streamlit/streamlit/tree/1.68.0/lib/streamlit/.agents/skills/developing-with-streamlit). Project mode creates symlinks under `.agents/skills/` and `.claude/skills/` to the active Python environment so the guidance stays version-matched. These links are machine-specific and should not be committed or copied into this toolbox.

On Windows, project mode requires symlink support (for example, Developer Mode). Without it, `streamlit skills` warns and falls back to installing a user-global meta-skill. Review that behavior before accepting the fallback if you only want a project-local install.
