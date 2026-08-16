# Day 01 — Engineering Foundation

**Date:** 2026-08-16  
**Engineer:** Rama Krishna Davuluri

## Objective

Build the basic digital engineering environment required for the TakeawayBoost Restaurant Alert Box project before beginning ESP32 hardware experiments.

## What I Learned

Today I learned the basic relationship between VS Code, Git, GitHub, local repositories, remote repositories, commits, staging, and pushing changes.

I also created the initial engineering structure for the TakeawayBoost Restaurant Alert Box.

## Git Concepts

### Git

Git is version-control software running on my computer.

It tracks changes to files and allows me to create a history of the project.

### GitHub

GitHub is an online service where a remote copy of a Git repository can be stored and shared.

### Repository

A repository is a project whose files and history are managed by Git.

### Working Directory

The working directory contains the files I am currently creating or modifying.

### Staging Area

The staging area contains the changes that I have selected for the next commit.

I move changes into the staging area using:

git add

### Commit

A commit saves a snapshot of staged changes into the local Git history.

A commit exists locally until it is pushed.

### Commit Message

A commit message is mainly for humans.

It describes what changed in a commit so that the project history is understandable later.

### Push

git push sends committed changes from the local Git repository to the remote repository on GitHub.

Uncommitted changes are not pushed.

## Git Workflow Practiced

Change file
↓
git status
↓
git add
↓
git commit
↓
git push
↓
GitHub

## Git Commands Practiced

- git --version
- git config --global user.name
- git config --global user.email
- git init
- git branch -M main
- git status
- git add
- git commit
- git remote add origin
- git remote -v
- git push
- git rev-parse --show-toplevel

## VS Code Setup

I verified that:

- VS Code detects Git
- The integrated terminal works
- Source Control is available
- VS Code is connected to my GitHub account
- My engineering GitHub identity is configured

## GitHub Identity

**Name:** Rama Krishna Davuluri  
**GitHub username:** ramakrishnadavuluri

## Practice Repository

I created a temporary repository to practice the Git workflow.

Repository:

github-vscode-test

I completed two commit and push cycles.

This helped me understand the difference between:

- modifying a file
- staging a change
- committing locally
- pushing to GitHub

## Product Work Completed

The real project repository was created:

takeawayboost-alert-box

The initial product definition was written in README.md.

The first product behavior document was created.

Initial failure cases were identified for:

- Wi-Fi loss
- TakeawayBoost server availability
- duplicate orders
- power loss
- acknowledge button behavior
- device restart

## Product Decisions

V1 hardware concept:

- ESP32-C3
- Wi-Fi
- USB power
- status LED
- buzzer
- physical acknowledge button
- TakeawayBoost communication
- firmware update capability

V1 deliberately excludes:

- battery
- mains power
- display
- printer
- NFC
- sensors

## What I Struggled With

While creating the repository structure, I accidentally created folders inside each other instead of creating them at the project root.

There was also a typo where I created a folder named "docus" instead of "docs".

This caused the VS Code Explorer structure to look confusing.

Instead of blindly deleting folders, we verified the filesystem using commands such as:

- Get-ChildItem
- Test-Path
- tree

The incorrect empty folder structure was then removed and the correct structure was created.

## Engineering Lesson From the Mistake

Do not trust only what the graphical interface appears to show.

When something looks wrong:

1. Stop changing things.
2. Inspect the real state.
3. Verify assumptions.
4. Make the smallest safe correction.
5. Verify again.

This is especially important when working later with firmware, hardware, Git, and production systems.

## Current Repository Structure

takeawayboost-alert-box/
├── README.md
├── docs/
│   ├── product-behavior.md
│   └── learning-log/
│       └── day-01.md
├── firmware/
├── hardware/
├── tests/
├── experiments/
└── tools/

## Questions for CTO

- How will the Alert Box authenticate with TakeawayBoost?
- How will new-order messages reach the ESP32?
- How should Wi-Fi reconnection behave?
- How will duplicate order alerts be prevented?
- What information should survive a device restart?
- How should firmware updates eventually work?

These are questions to investigate later, not implementation tasks for Day 1.

## Tomorrow's Objective

Continue building embedded-engineering fundamentals and prepare for the first ESP32 experiments without rushing directly into product firmware.

The goal is to understand the system before implementing it.