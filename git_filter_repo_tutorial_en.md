# git-filter-repo Guide

[中文版](git_filter_repo_tutorial.md)

The history rewriting tool recommended by the Git project, used for cleaning up sensitive data, shrinking repo size, and similar tasks.

> Official Repo: https://github.com/newren/git-filter-repo

The content below has been tested with the latest git-filter-repo and git 2.47.

---

## Why git-filter-repo

### Common use cases

| Use case              | Description                                             |
| --------------------- | ------------------------------------------------------- |
| Remove sensitive data | Passwords, API keys, tokens committed by accident       |
| Shrink repo size      | Remove large files from history (videos, zip, etc.)     |
| Extract a directory   | Split part of a monorepo into a new repo                |
| Batch changes         | Replace text in all history, change author information  |

### Why not git filter-branch

Git no longer recommends `git filter-branch` (its documentation suggests using `git filter-repo` instead), because:

- **Poor performance**: filter-branch is very slow on large repos, filter-repo is orders of magnitude faster
- **Error-prone**: filter-branch has many pitfalls that can easily corrupt history
- **Limited features**: filter-repo provides many more advanced features

---

## Installation

### Requirements

- Git >= 2.36.0
- Python >= 3.6

### How to install

```bash
# pip
pip install git-filter-repo

# macOS
brew install git-filter-repo

# Ubuntu/Debian
apt install git-filter-repo

# verify
git filter-repo --version
```

It is actually just a single Python file, so you can also download `git-filter-repo` from the official repo and put it in your `PATH`.

---

## Core Concepts

### The chain reaction of rewriting history

A commit ID is calculated from the content of the commit (files, parent commit ID, author, message, etc.).

When any content changes, the commit ID changes. Since every commit points to its parent, this causes a **chain reaction**:

```
Original history:  A → B → C → D → E
                       ↑
              (sensitive data here)

After running filter-repo:

1. A is not changed at all → hash stays the same
2. Rebuild B' (sensitive data replaced → tree changes → hash changes)
3. Rebuild C' (parent changes from B to B' → hash changes)
4. Rebuild D' (parent changes from C to C' → hash changes)
5. Rebuild E' (parent changes from D to D' → hash changes)

New history:  A → B' → C' → D' → E'
```

Even though the content of C, D, E did not change, their hashes change because the parent commit ID changed.

In other words, **starting from the first modified commit, all later commit IDs change**,

while the commits before it (like A above) are not affected.

### How it works underneath

```
git fast-export → filter the stream → git fast-import
```

git-filter-repo uses Git's fast-export/import mechanism and works directly on the underlying data format, so it is very fast.

---

## Common Commands

### 1. Remove specific files

Remove files from all history:

```bash
git filter-repo --path <file path> --invert-paths
```

Examples:

```bash
# remove the .env file
git filter-repo --path .env --invert-paths

# remove a whole directory
git filter-repo --path secrets/ --invert-paths

# remove multiple files
git filter-repo --path .env --path credentials.json --invert-paths
```

### 2. Replace sensitive text

Replace specific text in history with something else:

```bash
# create the replacement rules file
echo 'old_password==>REDACTED' > replacements.txt
echo 'api_key_123==>API_KEY_PLACEHOLDER' >> replacements.txt

# run the replacement
git filter-repo --replace-text replacements.txt
```

Rule format:

```
original text==>replacement text
regex:regular expression==>replacement text
glob:wildcard pattern==>replacement text
```

Note:

- `glob:` and `regex:` both match **text inside file contents**, not file names

  (for example `glob:*.txt==>X` replaces the text `notes.txt` appearing in a file with `X`, it does not process `.txt` files)

- If you omit `==>replacement text`, the default replacement is `***REMOVED***`

- `--replace-text` only handles file contents. To replace text in commit messages, use `--replace-message`

### 3. Keep only specific directories

```bash
# keep only the src/ directory and remove everything else (paths are still src/xxx)
git filter-repo --path src/

# keep multiple directories
git filter-repo --path src/ --path docs/
```

Note that `--path src/` only removes everything else. File paths do not change, it is still `src/app.py`.

If you want to **extract a subdirectory as the repo root** (`src/app.py` becomes `app.py`), use:

```bash
git filter-repo --subdirectory-filter src
```

### 4. Move everything into a subdirectory

Move the whole repo content under a subdirectory (`app.py` becomes `<new directory>/app.py`):

```bash
git filter-repo --to-subdirectory-filter <new directory>
```

### 5. Change author information

```bash
# create the mailmap file
echo 'New Name <new@email.com> Old Name <old@email.com>' > mailmap

# run it
git filter-repo --mailmap mailmap
```

Both author and committer are changed.

### 6. Remove large files

```bash
# remove files larger than 10MB
git filter-repo --strip-blobs-bigger-than 10M
```

---

## Real Examples

### Example: remove a JWT token from history

Scenario: a JWT token was written into a config file and committed by accident.

**The first thing to do is always to revoke the token and issue a new one**,

because once it has been pushed, you should assume it has leaked. Rewriting history is only the cleanup.

```bash
# Step 0: make a fresh clone to work on (recommended)
git clone <repo-url> clean-repo
cd clean-repo

# Step 1: confirm the sensitive data exists
git log --all -p -S "eyJhbGciOiJIUzI1NiIs" --oneline

# Step 2: option A - remove the whole file
git filter-repo --path config/settings.json --invert-paths

# Step 2: option B - only replace the sensitive content
echo 'eyJhbGciOiJIUzI1NiIs...full token...==>REDACTED_TOKEN' > ../replacements.txt
git filter-repo --replace-text ../replacements.txt

# Step 3: verify it is gone
git log --all -p -S "eyJhbGciOiJIUzI1NiIs" --oneline
# there should be no output

# Step 4: add the remote back (filter-repo removes origin automatically)
git remote add origin <repo-url>

# Step 5: force push to the remote
git push origin --force --all
git push origin --force --tags
```

(Keep `replacements.txt` outside the repo so that you do not commit it by accident.)

### Example: shrink repo size

```bash
# find large files
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  awk '/^blob/ {print $3, $4}' | \
  sort -rn | head -20

# or use filter-repo's built-in analysis (it does not modify anything)
# the report is generated under .git/filter-repo/analysis/
git filter-repo --analyze

# remove files larger than 50MB
git filter-repo --strip-blobs-bigger-than 50M
```

After filter-repo finishes, it automatically expires the reflog and runs `git gc --prune=now`,

so `.git` becomes smaller right away and you do not need to run `git gc` yourself.

(Running `git gc` alone cannot remove large files that still exist in history, see [git gc](README_en.md#git-gc))

---

## Notes

### 1. Back up first, and work on a fresh clone

filter-repo operations are irreversible, so always back up before running it:

```bash
# create a full backup
git clone --mirror <repo> backup.git
```

The officially recommended way is to **make a fresh clone and run filter-repo on that clone**,

so the original repo is your backup.

### 2. When is --force needed

By default filter-repo only runs on a "fresh clone".

If the repo does not look like it was just cloned (for example it has reflog entries or unpushed changes), it aborts:

```text
Aborting: Refusing to destructively overwrite repo history since
this does not look like a fresh clone.
Please operate on a fresh clone instead.  If you want to proceed
anyway, use --force.
```

You then have two choices:

- Make a fresh clone and run it there (recommended)
- Make sure you have a backup, then add `--force`

```bash
git filter-repo --path secret.txt --invert-paths --force
```

Additional note: when you run filter-repo a second or third time in the same repo, you do **not** need `--force`,

because it remembers that it has already run through the `.git/filter-repo/already_ran` file.

So do not delete the `.git/filter-repo` folder (after deleting it you will be asked for `--force` again).

### 3. origin is removed automatically

After filter-repo finishes, the `origin` remote is **removed automatically**.

This is an intentional safety measure to prevent you from accidentally mixing old and new history.

So before pushing, add the remote back and then force push:

```bash
git remote add origin <repo-url>

git push origin --force --all
git push origin --force --tags
```

### 4. Working in a team

After history is rewritten, everyone else's existing clones still have the old history.

It is recommended that everyone **simply clones again**:

```bash
git clone <repo>
```

If you must keep using the old folder, you can force sync (local unpushed commits will be lost):

```bash
git fetch origin
git reset --hard origin/main
```

Never use `git pull`. It merges the old history with the new history,

and if that is pushed, everything you removed comes back, and the commits are duplicated.

### 5. What changes after rewriting

| Item             | Changed?                                                                    |
| ---------------- | --------------------------------------------------------------------------- |
| Commit ID (hash) | Changes for every commit starting from the first modified one               |
| Commit time      | Unchanged                                                                   |
| Commit message   | Unchanged (but old commit hashes mentioned in messages are updated to new)  |
| Author info      | Unchanged (unless mailmap is used)                                          |
| Empty commits    | Commits that become empty because of filtering are removed automatically    |

### 6. Extra reminders for sensitive data

- Once a password or token has been pushed, **revoke and rotate it first**. Do not rely only on rewriting history

- Even after a force push, old commits on platforms like GitHub may still be visible through PRs, forks, and caches.

  If necessary, contact the platform's support to have them removed

- For this scenario the tool provides the `--sensitive-data-removal` option and a complete procedure, see the official manual

---

## References

- [Official GitHub Repo](https://github.com/newren/git-filter-repo)
- [Official manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html)
- [Git's recommendation](https://git-scm.com/docs/git-filter-branch#_warning)
