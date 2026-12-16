# Experiment 3 — Stash Changes and Switch Branches

## Aim
Stash changes, switch branches, and then apply the stashed changes.

## Definitions
- **Stash:** temporary stack that stores uncommitted tracked-file changes.
- **Apply:** restore a stash but leave it in the stash list.
- **Pop:** restore a stash and remove that entry.

## Procedure: command, then comment

### Step 1 — Make an uncommitted edit to a tracked file.
    echo "Temporary edit" >> README.md
**Comment:** README.md ko apne repository ke kisi existing tracked file se replace kar sakti ho.

### Step 2 — Check the pending edit.
    git status
**Comment:** Edited file modified ke neeche dikhni chahiye.

### Step 3 — Save the edit in the stash.
    git stash save "Work in progress on report"
**Comment:** Manual wala command modified tracked changes ko temporary stash entry mein save karta hai aur working tree clean karta hai. Newer Git mein git stash push -m "Work in progress on report" bhi use hota hai.

### Step 4 — Confirm the working tree is clean.
    git status
**Comment:** Stash successful ho to pending edit working tree mein nahi dikhegi.

### Step 5 — View the stash list.
    git stash list
**Comment:** Saved entry stash@{0} ke roop mein aur message ke saath dikhni chahiye.

### Step 6 — Switch to the required existing branch.
    git checkout target-branch
**Comment:** target-branch ko apni repository ke actual branch name se replace karo.

### Step 7 — Apply the latest stash on this branch.
    git stash apply
**Comment:** Saved changes current branch par wapas aayenge; stash list mein entry bani rahegi. Apply karke entry hatani ho to git stash pop use karo.

### Step 8 — Check the restored changes.
    git status
**Comment:** Re-applied file modified ke neeche dikhni chahiye.

## Expected output
Stash ke baad clean working tree; apply ke baad file modified. Stash tracked files ko default roop se save karta hai.

## Observation — paste your terminal output here

