# README

This repository provides infastructure for the project to _[Briefly describe the aims and context of the analysis or research project here.]_

See [Workspace setup](#workspace-setup) for details on how to set up a [multi-repository R-based development environment](#multi-repository-workflow) and a [containerised development environment](#r-development-container) for this project.

## Contact

For more information, please contact:  
- [Name], [Email Address]  
- [Name], [Email Address]

## Links

- [URLs to data sources (e.g. OneDrive), GitHub repositories, publications, etc.]

## Details

[Methods, timeline, team, data sources, software/tools, etc.]

## Workspace setup

This repository provides infrastructure for a multi-repository R-based research project.
It can be used both to **set up a containerised development environment** and to **manage a VS Code workspace spanning multiple repositories** — both of which are optional.

<!--

You may use this repository:

- as part of an existing project, to quickly reproduce or continue analysis, or  
- as a starting point for new projects with similar infrastructure needs.

!-->

### Multi-repository workflow

This repo supports easy setup of a multi-repository workspace on Linux, macOS or Windows.

1. **Specify repositories**  
   Edit `repos.list` in the root. See its header for format details.

2. **Clone repositories**  
   ```bash
   scripts/clone-repos.sh
   ```

  * Works on any OS with Git.
  * On Windows, run in Git Bash (from Git for Windows).

3. **Create a VS Code workspace (optional)**

   ```bash
   scripts/vscode-workspace-add.sh
   ```

   * Requires any version of `Python` or the `jq` utility.
   * Then in VS Code: **File → Open Workspace from File…** → select `entire-project.code-workspace`.

### R development container

A ready-to-use devcontainer config is provided under `.devcontainer/devcontainer.json`.

#### Shared R and Bioconductor image

The default and prebuild configurations use the same published image from `v1.19.0`.

```text
ghcr.io/miguelrodo/devcontainers-main@sha256:615ab3d212b00977847d3703068eb3187f97416113fc6a3a4f35df0420e939ff
```

The image includes Quarto, arf and renv-cache 1.19.1. When the container starts,
the workspace hook reads `repos.list` and clones the listed repositories.
Check your access to private repositories before opening the workspace.
Restore project dependencies from the intended lockfile with
`renv-cache-restore --restore` in the project directory.

When upgrading, change both image references together and rebuild. To roll
back, restore both previous references and use compatible runtime storage.
See the [image guide](https://miguelrodo.github.io/devcontainers/).

#### Optional dotfiles

For additional shell and editor configuration, review the
[SATVILab dotfiles](https://github.com/SATVILab/dotfiles) and follow the
installation instructions there.
