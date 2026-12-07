# Git — Version Control Study Notes

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Practical Git study notes and a minimal sandbox repository covering day-to-day version control workflows—from initializing repositories and staging commits to branching, merging, ignoring paths, and syncing with remotes. Built as a quick-reference CLI guide paired with lightweight practice files used to exercise commits and `.gitignore` rules.

> Practical Git course notes and sandbox repository (January 2022). The original notes are written in **Spanish** and archived in [docs/notes-es.md](docs/notes-es.md); this README translates and restructures the reference into English.

## Overview

This repository captures foundational Git concepts and command-line workflows practiced during an introductory version control course in January 2022 (with a June 2022 update adding `git log --stat`). It combines:

- **A concise CLI reference** covering Git's three-area model, identity configuration, staging, committing (including Vim commit-message entry), inspection, branching, merging, remote sync, and `.gitignore`.
- **Original Spanish notes** preserved in [docs/notes-es.md](docs/notes-es.md) so the original study material stays intact alongside the English guide.
- **A small practice sandbox** under `Practica Git/` (`index.html` and `app.js`) paired with a root [`.gitignore`](.gitignore) rule (`Practica Git/Test`) used to test tracking, commits, and excluded paths.

## Features

- **Core Git mental model**: Explains distributed version control and the progression across Working Directory, Staging Area, Local Repository, and Remote Repository.
- **Identity configuration**: Reading and setting global `user.name` and `user.email` values with `git config`.
- **Staging and commit workflow**: Initializing or cloning repositories, checking status and diffs, staging specific files or directories, and recording snapshots via `git commit` (both inline `-m` and Vim editor steps).
- **History and rollback**: Inspecting commit logs (`git log`, `git log --stat`) and discarding unstaged file edits (`git checkout -- <file>`).
- **Branching and collaboration**: Creating and switching branches (`git branch`, `git checkout <branch>`), merging branches (`git merge`), and syncing with remotes (`git push`, `git pull`).
- **Path exclusion example**: Live `.gitignore` configuration demonstrating how untracked folders (`Practica Git/Test`) are excluded from version control.

## Architecture

### Core file lifecycle and remote sync

```mermaid
flowchart LR
    IG[".gitignore<br/>excludes untracked paths"] -.-> WD
    WD["Working Directory<br/>edit files locally"] -->|"git add"| SA["Staging Area<br/>index next snapshot"]
    SA -.->|"git diff / git checkout -- file"| WD
    SA -->|"git commit"| LR[("Local Repository<br/>commit history")]
    LR -->|"git push"| RR[("Remote Repository<br/>shared upstream")]
    RR -->|"git pull / git clone"| LR
```

| Area | Role |
| :--- | :--- |
| **Working Directory** | Local checkout where files are created and edited before staging. |
| **Staging Area (Index)** | Intermediate buffer holding the exact changes queued for the next commit. |
| **Local Repository** | Local `.git` object store holding committed snapshots, branches, and full history. |
| **Remote Repository** | Shared server repository synchronized through `git clone`, `git pull`, and `git push`. |

### Feature branch and merge workflow

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Add practice files"
    branch feature
    checkout feature
    commit id: "Update app.js"
    commit id: "Add .gitignore rule"
    checkout main
    merge feature id: "Merge feature into main"
    commit id: "Document git log --stat"
```

## Course contents

### User identity configuration

```bash
git config user.name                                  # Check configured user name
git config user.email                                 # Check configured user email
git config --global user.name "<Your Name>"           # Set global user name
git config --global user.email "<your-email>"         # Set global user email
```

### Command quick reference

| Command | Purpose |
| :--- | :--- |
| `git init` | Initialize a new local Git repository in the current directory. |
| `git clone <url>` | Clone an existing remote repository locally. |
| `git status` | Show untracked, modified, and staged files. |
| `git diff` | Show unstaged changes between the Working Directory and Staging Area. |
| `git add <file>` / `git add .` | Stage one file or all modified/untracked files for the next commit. |
| `git commit` | Record staged changes as a snapshot, opening the default editor (e.g., Vim). |
| `git commit -m "<message>"` | Commit staged changes with an inline message. |
| `git checkout -- <file>` | Discard unstaged edits in the Working Directory for `<file>`. |
| `git branch` | List branches or create a new branch (`git branch <name>`). |
| `git checkout <branch>` | Switch the Working Directory to another branch. |
| `git merge <branch>` | Merge another branch's history into the current branch. |
| `git push` | Upload local commits to the configured remote repository. |
| `git pull` | Fetch and integrate changes from the remote repository. |
| `git log` / `git log --stat` | View commit history, optionally with per-commit file change summaries. |

**Writing a commit message in Vim** (when running `git commit` without `-m`): press `i` to enter insert mode, type the message, press `Esc`, then type `:wq` and press Enter to write and quit.

### Ignoring files

Add file or directory paths to a `.gitignore` file at the repository root. This repo's [`.gitignore`](.gitignore) excludes a local test path:

```text
Practica Git/Test
```

### Official references

- [Git Official Website](https://git-scm.com/)
- [Git Reference Documentation](https://git-scm.com/docs)

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Version control | Git CLI |
| Study notes | Markdown (English README + original Spanish notes) |
| Practice sandbox | HTML5, JavaScript |
| Path filtering | `.gitignore` |

## Getting started

### Prerequisites

- [Git](https://git-scm.com/) installed to clone the repo and run the example commands.
- Any Markdown viewer (GitHub, VS Code, or terminal pager) to read the notes; optionally a web browser or Node.js to inspect the two minimal sandbox files.

### Browse the notes and practice files

```bash
git clone https://github.com/benedetto597/Git-Control-de-Versiones.git
cd Git-Control-de-Versiones

# Review the repository's own commit history
git log --stat

# Read the original Spanish notes in the terminal
cat docs/notes-es.md               # PowerShell: Get-Content docs/notes-es.md
```

The files inside `Practica Git/` (`index.html` is a minimal HTML5 boilerplate and `app.js` logs `'Practica Git'`) are lightweight sandbox fixtures created while practicing `git add`, `git commit`, and `.gitignore`—not a standalone web application. You can open [Practica Git/index.html](Practica%20Git/index.html) directly in a browser or run the script with Node.js:

```bash
node "Practica Git/app.js"
```

## Project structure

```text
Git-Control-de-Versiones/
├── README.md              # English overview, workflow diagrams, and command reference
├── docs/
│   └── notes-es.md        # Original Spanish study notes (January 2022)
├── Practica Git/
│   ├── index.html         # Minimal HTML5 boilerplate used to practice commits
│   └── app.js             # One-line JS fixture (`console.log('Practica Git')`)
├── .gitignore             # Excludes `Practica Git/Test` from version control
└── LICENSE                # MIT License
```

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
