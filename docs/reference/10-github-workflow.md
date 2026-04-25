# Reference 10: GitHub Workflow for Solo Developers

Covers: Setting up Git, the correct Godot `.gitignore`, commit conventions,
connecting a project to GitHub, and a simple branching strategy for solo development.

---

## 10.1 Why Use Git?

Even working alone, Git provides:

- Undo anything: "Something broke two hours ago" resolves with `git revert`
- Safe experiments: create a branch, try a system, merge or discard
- Full history: see exactly what changed and when
- Offsite backup: GitHub stores the project; a local machine failure loses nothing

---

## 10.2 Installing Git

1. Download from [git-scm.com](https://git-scm.com/downloads)
2. Install with default options
3. Open a terminal (Windows: Git Bash or Command Prompt; macOS: Terminal)
4. Configure identity:

```bash
git config --global user.name "Developer Name"
git config --global user.email "email@example.com"
```

---

## 10.3 The Godot `.gitignore`

This file tells Git which Godot-generated files to ignore. ⁽[⁴³](citations.md#43)⁾ ⁽[⁴⁴](citations.md#44)⁾ ⁽[⁴⁵](citations.md#45)⁾

Create a file named `.gitignore` in the root of the Godot project folder:

```
# Godot 4+ generated cache -- NEVER commit this folder
.godot/

# Old Godot 3 import folder (included for safety)
.import/

# Export configuration (contains local paths, not portable)
export.cfg
export_presets.cfg

# Auto-generated translation files
*.translation

# Mono/C# files (only relevant when using C#)
.mono/
data_*/
mono_crash.*.json

# OS-specific files
.DS_Store
Thumbs.db
Desktop.ini
*~

# IDE files
.vscode/
.idea/
*.code-workspace
```

The `.godot/` folder contains Godot's imported asset cache. It is regenerated automatically
when the project is opened, so it should never be committed. Committing it causes conflicts
and inflates repository size. ⁽[⁴⁴](citations.md#44)⁾ ⁽[⁴⁵](citations.md#45)⁾

---

## 10.4 Connecting to the GitHub Repository

The guide repository is named `Godot-Incremental-Game-Guide`.

### Option A: Clone the existing repo first (recommended)

```bash
# Navigate to where projects live
cd C:\GodotProjects

# Clone the GitHub repo
git clone https://github.com/YOUR_USERNAME/Godot-Incremental-Game-Guide.git

# The folder is now created
# Open it in Godot: Project Manager -> Browse -> select the cloned folder
```

### Option B: Connect an existing Godot project to GitHub

If a Godot project already exists and needs to be pushed to GitHub:

```bash
# Navigate to the Godot project folder
cd C:\GodotProjects\MyIdleGame

# Initialize Git
git init

# Create .gitignore (paste content from section 10.3), then:
git add .gitignore
git commit -m "chore: add Godot gitignore"

# Add all project files
git add .
git commit -m "feat: initial project setup"

# Connect to GitHub repo
git remote add origin https://github.com/YOUR_USERNAME/Godot-Incremental-Game-Guide.git
git branch -M main
git push -u origin main
```

---

## 10.5 Daily Workflow

```bash
# --- START OF WORK SESSION ---
git pull                    # get any remote changes (if working from multiple devices)

# --- MAKE CHANGES IN GODOT ---

# --- REVIEW WHAT CHANGED ---
git status                  # see which files changed
git diff                    # see the actual line changes

# --- SAVE THE WORK ---
git add .                   # stage all changes
git commit -m "feat: add skill XP system with mastery"

# --- PUSH TO GITHUB ---
git push                    # upload to GitHub (offsite backup)
```

---

## 10.6 Commit Message Conventions

Well-written commit messages make history readable at a glance:

```
Format: <type>: <short description>

Types:
  feat:     new feature added
  fix:      bug fixed
  refactor: code restructured (no new feature or bug fix)
  data:     added or modified game data (items, enemies, etc.)
  ui:       UI changes
  art:      added or modified art assets
  docs:     documentation updated
  chore:    maintenance (cleanup, file organization)

Examples:
  feat: implement woodcutting skill with mastery
  fix: combat auto-eat not triggering below 40% HP
  data: add tier 2 enemies (goblin, imp, skeleton)
  ui: add offline summary screen
  art: add skill icons for all gathering skills
  refactor: move item database to GameData autoload
```

Commits should be small and focused. One feature per commit is ideal. Committing
three days of work in a single message makes debugging and history review much harder.

---

## 10.7 Branching for Experiments

When attempting something risky, such as rewriting the combat system or adding a new
major mechanic, a branch keeps the main codebase safe:

```bash
# Create a branch for the experiment
git checkout -b feature/prestige-system

# Work on it and commit normally
git add .
git commit -m "feat: add prestige reset system skeleton"

# If it works, merge back to main
git checkout main
git merge feature/prestige-system
git push

# If it does not work, discard the branch entirely
git checkout main
git branch -D feature/prestige-system
# The main branch is untouched; the experiment is gone
```

---

## 10.8 Handling Large Binary Assets

Git LFS (Large File Storage) handles large binary files efficiently. ⁽[⁴³](citations.md#43)⁾

```bash
# Install Git LFS
git lfs install

# Track large file types
git lfs track "*.png"
git lfs track "*.ogg"
git lfs track "*.wav"
git lfs track "*.ttf"

# This creates a .gitattributes file -- commit it
git add .gitattributes
git commit -m "chore: configure Git LFS for binary assets"
```

GitHub provides 1 GB of free LFS storage. For a solo indie game, this is sufficient
for icons, UI art, and sound files.

---

## 10.9 Repo Folder Structure

For the `Godot-Incremental-Game-Guide` repo, the recommended structure is:

```
Godot-Incremental-Game-Guide/    <- GitHub repo root
+-- README.md
+-- CHANGELOG.md
+-- docs/
|   +-- complete-guide.md
|   +-- citations.md
|   +-- reference/              <- 11 reference files
|   +-- audit/
+-- game/                        <- The actual Godot project (optional, can be separate repo)
    +-- project.godot
    +-- .gitignore
    +-- autoloads/
    +-- scenes/
    +-- data/
    +-- assets/
```

Keeping the guide and the game as two separate repositories is also a clean approach.

---

## Sources

[43] anchorpoint.app/blog/git-version-control-for-godot -- Godot Git setup, LFS
[44] github.com/github/gitignore/blob/main/Godot.gitignore -- official Godot gitignore template
[45] github.com/godotengine/godot-demo-projects/.gitignore -- reference gitignore from Godot team

---

*Back to [Idle Mechanics](09-idle-mechanics.md) | Next: [Graphics (Affinity)](11-graphics-affinity.md)*
