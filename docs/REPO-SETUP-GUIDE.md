# Repository Setup Guide

This document describes the process of creating and publishing this GitHub repository, including handling multiple GitHub accounts.

## Overview

This repository was created to share the Interactive Walkthrough (IW) pattern with the developer community. The setup involved extracting documentation from a private project and publishing it as an open-source resource.

## Setup Steps

### 1. Create Local Project Structure

```bash
# Create project folder
mkdir -p ~/Projects/interactive-walkthrough
cd ~/Projects/interactive-walkthrough

# Copy pattern documentation
cp /path/to/source/PATTERNS-IW-INTERACTIVE-WALKTHROUGH.md ./INTERACTIVE-WALKTHROUGH-PATTERN.md
```

### 2. Create Supporting Files

Essential files for an open-source project:

| File | Purpose |
|------|---------|
| `README.md` | Project description, features, usage |
| `LICENSE` | MIT License for open sharing |
| `CONTRIBUTING.md` | Guidelines for contributors |

### 3. Initialize Git Repository

```bash
git init
git config user.name "Your Name"
git config user.email "your@email.com"
git add .
git commit -m "Initial commit: Interactive Walkthrough Pattern"
```

### 4. Create GitHub Repository

1. Go to https://github.com/new
2. **Repository name**: `interactive-walkthrough-pattern`
3. **Visibility**: Public
4. **Don't** initialize with README (already have one locally)
5. Click **Create repository**

### 5. Handle Multiple GitHub Accounts

If you have multiple GitHub accounts (e.g., work + personal), credential conflicts can occur.

#### Problem: 403 Permission Denied

```
remote: Permission to username/repo.git denied to username.
fatal: unable to access '...': The requested URL returned error: 403
```

#### Solution: Fine-Grained Personal Access Token

1. Go to https://github.com/settings/tokens?type=beta
2. Click **Generate new token**
3. Configure:
   - **Token name**: Descriptive name
   - **Expiration**: As needed
   - **Repository access**: "Only select repositories" → select your repo
   - **Permissions**: Contents → Read and write
4. Generate and copy token

#### Push with Token in URL

Bypass cached credentials by including token directly:

```bash
git push https://USERNAME:TOKEN@github.com/USERNAME/REPO.git main
```

### 6. Add Remote and Push

```bash
# Add GitHub as remote
git remote add origin https://github.com/USERNAME/interactive-walkthrough-pattern.git

# Push (with token if needed)
git push -u origin main
```

## Adding Examples

After initial push, add example content:

```bash
# Create examples folder
mkdir -p examples/aav-pattern-walkthrough/docs

# Copy example session files
cp /path/to/session/00-Session-Index.md examples/aav-pattern-walkthrough/
cp /path/to/session/docs/*.md examples/aav-pattern-walkthrough/docs/

# Commit and push
git add .
git commit -m "Add AAV pattern walkthrough example"
git push origin main
```

## Final Repository Structure

```
interactive-walkthrough-pattern/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── INTERACTIVE-WALKTHROUGH-PATTERN.md
├── docs/
│   └── REPO-SETUP-GUIDE.md
└── examples/
    └── aav-pattern-walkthrough/
        ├── README.md
        ├── 00-Session-Index.md
        └── docs/
            ├── 00-Comprehensive-Summary.md
            ├── 01-AAV-Pattern-Overview.md
            └── ...
```

## Troubleshooting

### macOS Keychain Credential Conflicts

If old credentials are cached:

1. Open **Keychain Access** app
2. Search for `github.com`
3. Delete the entries
4. Try push again

### SSH vs HTTPS

For multiple accounts, SSH with different keys per account is cleaner long-term:

```bash
# Generate key for personal account
ssh-keygen -t ed25519 -C "personal@email.com" -f ~/.ssh/id_personal

# Add to SSH config
cat >> ~/.ssh/config << EOF
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_personal
EOF

# Use custom host in remote URL
git remote set-url origin git@github-personal:USERNAME/REPO.git
```

---

*This guide was created while setting up this repository with Claude Code assistance.*
