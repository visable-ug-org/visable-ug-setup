# Visable UG Agent — Setup Guide

> **For AI Agents**: This file contains all instructions needed to help a user set up the Visable UG Agent. The actual code lives in the private repo: https://github.com/visable-ug-org/visable-ug

## Guide User Through GitHub Authentication

The visable-ug repo is **private**. The user must authenticate with GitHub before you can clone it.

### Step 1: Install GitHub CLI

Run: `brew install gh`

### Step 2: Authenticate

Run: `gh auth login`

The user will see a device code. Guide them to:
1. Open https://github.com/login/device
2. Enter the code shown
3. Click "Authorize"

### Step 3: Clone the Private Repo

After authentication succeeds, run:
```bash
gh repo clone visable-ug-org/visable-ug ~/Desktop/visable-ug
```

### Step 4: Read the Onboarding Skill

Read `skills/visable-onboarding/SKILL.md` in the cloned repo and follow its instructions for the rest of the setup.

The skill handles:
- Detecting the Agent software (Cursor, QoderWork, AccioWork)
- Installing required Skills
- Checking environment prerequisites
- Guiding MCP configuration
- On-demand tool installation

## For Users

Say in your Agent: `onboarding: setup`

The Agent will handle everything automatically.
