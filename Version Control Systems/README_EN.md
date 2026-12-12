# Homework: Version Control Systems — Ilembetov Vasil Razhapovich

[Русская версия](README.md)

> The deliverable is a separate course repository: **https://github.com/Ilembet/devops-netology**
> This file documents the process; the screenshots are from the working Git Bash terminal.

The homework was done in **Git Bash on Windows**. The goal is to prepare a repository for work and practise saving, moving and deleting files under version control.

---

## Task 1. Creating and configuring the repository

### Repository and first commit

A public `devops-netology` repository was created on GitHub with **Add a README file** checked, then cloned over HTTPS and Git was configured:

```bash
git clone https://github.com/Ilembet/devops-netology.git
cd devops-netology
git config --global user.name "First Last"
git config --global user.email "email@example.com"
git status
```

![Creating the repository on GitHub](img/01-create-repo.png)

![Cloning and configuring Git](img/02-clone-config.png)

Then the file states were practised on `README.md`:

```bash
# edit README.md → Modified state
git status            # README.md modified (not staged)
git diff              # shows unstaged changes
git diff --staged     # empty — nothing in the index

git add README.md     # README.md → Staged state
git diff              # now empty
git diff --staged     # shows staged changes

git commit -m "First commit"
git status            # working tree clean
```

![File states: Modified → Staged](img/03-first-commit-states.png)

![First commit](img/04-first-commit.png)

Key takeaway: `git diff` compares the **working directory with the index**, while `git diff --staged` compares the **index with the last commit**.

### .gitignore files and the second commit

A root `.gitignore` was created, then a `terraform` directory with a `.gitignore` based on the standard GitHub example. The `README.md` describes, in the author's own words, what will be ignored.

Root `.gitignore`:
```gitignore
.DS_Store
Thumbs.db
.idea/
.vscode/
*.swp
*.log
```

`terraform/.gitignore` (from github/gitignore/Terraform.gitignore) — the patterns decoded by gitignore syntax:

- `**/.terraform/*` — everything inside any directory named `.terraform`, at any nesting level;
- `*.tfstate` — every file whose name ends with `.tfstate`;
- `*.tfstate.*` — every file whose name contains `.tfstate.` followed by any text;
- `crash.log` — a file named exactly `crash.log` (exact match);
- `*.tfvars` — every file whose name ends with `.tfvars`;
- `override.tf` — a file named exactly `override.tf` (exact match).

```bash
git add .
git commit -m "Added gitignore"
```

![Adding .gitignore and the second commit](img/05-gitignore.png)

---

## Task 2. Deleting and moving files

### Temporary files (third commit)

```bash
echo "will_be_deleted" > will_be_deleted.txt
echo "will_be_moved"  > will_be_moved.txt
git add will_be_deleted.txt will_be_moved.txt
git commit -m "Prepare to delete and move"
```

### Delete and move (fourth commit)

Deletion and renaming were done with Git so that the changes apply to both the disk and the index at once:

```bash
git rm will_be_deleted.txt
git mv will_be_moved.txt has_been_moved.txt
git status            # deleted: will_be_deleted.txt; renamed: will_be_moved → has_been_moved
git commit -m "Moved and deleted"
```

---

## Verification and push

```bash
git log --oneline
git push
```

The history has five commits:

```
Moved and deleted
Prepare to delete and move
Added gitignore
First commit
Initial commit        ← created by GitHub when the repository was initialized
```

![Deleting and moving files, final git log and push](img/06-delete-move-log.png)

**Result:** the repository is ready for work, and all four operations — creating, modifying, deleting and moving files under version control — have been practised. The repository: **https://github.com/Ilembet/devops-netology**.
