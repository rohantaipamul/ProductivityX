# How to Push ProductivityX to GitHub

Complete step-by-step guide to push your project to GitHub using Git commands.

## Prerequisites

1. **Git installed** on your machine
   - Check if installed: `git --version`
   - Download: https://git-scm.com/download/win

2. **GitHub account** created
   - Sign up at: https://github.com

---

## Method 1: Push to New GitHub Repository

### Step 1: Create a New Repository on GitHub

1. Go to https://github.com and sign in
2. Click the **"+"** icon in the top right
3. Select **"New repository"**
4. Fill in:
   - **Repository name**: `ProductivityX` (or your preferred name)
   - **Description**: "Personal Productivity Management System - MERN Stack"
   - **Visibility**: Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click **"Create repository"**

### Step 2: Initialize Git in Your Project

Open PowerShell or Command Prompt in your project directory:

```bash
# Navigate to your project directory
cd "F:\Project 2025\ProductivityX"

# Initialize Git repository
git init
```

### Step 3: Add All Files to Git

```bash
# Add all files to staging area
git add .
```

### Step 4: Create Initial Commit

```bash
# Create your first commit
git commit -m "Initial commit: ProductivityX MERN stack application"
```

### Step 5: Add GitHub Remote

```bash
# Add GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/ProductivityX.git

# Example:
# git remote add origin https://github.com/johndoe/ProductivityX.git
```

### Step 6: Push to GitHub

```bash
# Push to GitHub (main branch)
git branch -M main
git push -u origin main
```

**Note**: If this is your first time, GitHub will ask for authentication:
- **Username**: Your GitHub username
- **Password**: Use a Personal Access Token (not your GitHub password)
  - See "Creating Personal Access Token" section below

---

## Method 2: Using SSH (Recommended for Frequent Use)

### Step 1: Generate SSH Key (if you don't have one)

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Press Enter to accept default file location
# Enter a passphrase (optional but recommended)
```

### Step 2: Add SSH Key to GitHub

```bash
# Copy your public key
cat ~/.ssh/id_ed25519.pub
# Or on Windows:
type C:\Users\YourUsername\.ssh\id_ed25519.pub
```

1. Copy the entire output
2. Go to GitHub → Settings → SSH and GPG keys
3. Click "New SSH key"
4. Paste your key and save

### Step 3: Use SSH URL Instead

```bash
# Remove HTTPS remote
git remote remove origin

# Add SSH remote
git remote add origin git@github.com:YOUR_USERNAME/ProductivityX.git

# Push
git push -u origin main
```

---

## Complete Command Sequence (Quick Reference)

```bash
# 1. Navigate to project
cd "F:\Project 2025\ProductivityX"

# 2. Initialize Git
git init

# 3. Add all files
git add .

# 4. Commit
git commit -m "Initial commit: ProductivityX MERN stack application"

# 5. Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/ProductivityX.git

# 6. Rename branch to main
git branch -M main

# 7. Push to GitHub
git push -u origin main
```

---

## Creating Personal Access Token (For HTTPS)

Since GitHub no longer accepts passwords, you need a Personal Access Token:

### Step 1: Generate Token

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click **"Generate new token (classic)"**
3. Give it a name: `ProductivityX Access`
4. Select scopes:
   - ✅ `repo` (Full control of private repositories)
5. Click **"Generate token"**
6. **COPY THE TOKEN IMMEDIATELY** (you won't see it again!)

### Step 2: Use Token as Password

When Git asks for password, paste your Personal Access Token instead.

---

## Future Updates: Push Changes

After making changes to your code:

```bash
# 1. Check status
git status

# 2. Add changed files
git add .

# Or add specific files:
git add backend/routes/tasks.js
git add frontend/src/pages/Dashboard.jsx

# 3. Commit changes
git commit -m "Description of your changes"

# 4. Push to GitHub
git push
```

---

## Useful Git Commands

### View Status
```bash
git status
```

### View Commit History
```bash
git log
```

### View Remote Repositories
```bash
git remote -v
```

### Pull Latest Changes
```bash
git pull origin main
```

### Create New Branch
```bash
git checkout -b feature/new-feature
```

### Switch Branch
```bash
git checkout main
```

### View Branches
```bash
git branch
```

### Discard Changes
```bash
# Discard all uncommitted changes
git reset --hard

# Discard specific file
git checkout -- filename.js
```

---

## Troubleshooting

### Error: "remote origin already exists"

```bash
# Remove existing remote
git remote remove origin

# Add new remote
git remote add origin https://github.com/YOUR_USERNAME/ProductivityX.git
```

### Error: "failed to push some refs"

```bash
# Pull first, then push
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Error: "authentication failed"

1. Make sure you're using Personal Access Token, not password
2. Or switch to SSH method (see Method 2 above)

### Error: "repository not found"

1. Check repository name is correct
2. Make sure repository exists on GitHub
3. Verify you have access to the repository

### Forgot to Add .env to .gitignore

If you accidentally committed sensitive files:

```bash
# Remove from Git (but keep local file)
git rm --cached backend/.env
git rm --cached frontend/.env

# Commit the removal
git commit -m "Remove .env files from repository"

# Push
git push
```

---

## Best Practices

### 1. Always Check .gitignore

Make sure `.gitignore` includes:
- `node_modules/`
- `.env` files
- Build/dist folders
- Log files

### 2. Write Meaningful Commit Messages

```bash
# Good
git commit -m "Add task scheduling feature"
git commit -m "Fix authentication bug"
git commit -m "Update dashboard UI"

# Bad
git commit -m "update"
git commit -m "fix"
git commit -m "changes"
```

### 3. Commit Frequently

Don't wait too long between commits. Commit logical units of work.

### 4. Pull Before Push

```bash
git pull origin main
git push origin main
```

---

## Quick Setup Script

Save this as `push-to-github.ps1` (PowerShell script):

```powershell
# PowerShell script to push to GitHub
$repoName = Read-Host "Enter GitHub repository name"
$username = Read-Host "Enter your GitHub username"

git init
git add .
git commit -m "Initial commit: ProductivityX MERN stack application"
git branch -M main
git remote add origin "https://github.com/$username/$repoName.git"
git push -u origin main
```

Run with:
```bash
powershell -ExecutionPolicy Bypass -File push-to-github.ps1
```

---

## Summary

**First Time Setup:**
1. Create repository on GitHub
2. `git init`
3. `git add .`
4. `git commit -m "Initial commit"`
5. `git remote add origin https://github.com/USERNAME/REPO.git`
6. `git branch -M main`
7. `git push -u origin main`

**Regular Updates:**
1. `git add .`
2. `git commit -m "Your message"`
3. `git push`

That's it! Your ProductivityX project is now on GitHub! 🚀

