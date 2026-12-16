# Experiment 12 — Undo a Commit with Revert

## Aim
Undo the changes introduced by a specified commit, for example commit ID abe123.

## Definitions
- **git revert:** selected commit ke inverse changes ke saath naya commit banata hai; purani history rehti hai.
- **git reset:** branch pointer move karta hai aur local history rewrite kar sakta hai.
- **Shared/published commit:** remote par push ya collaborators ke saath share kiya hua commit.

## Procedure: command, then comment

### Step 1 — Find or confirm the commit ID.
    git log --oneline
**Comment:** History mein question wala commit locate karo. COMMIT-ID ko uske actual ID se replace karna hai.

### Step 2 — Revert that commit.
    git revert COMMIT-ID
**Comment:** Git original change ko reverse karne wala naya commit banata hai. Editor khule to suggested message save karke close karo.

### Step 3 — Verify the latest history.
    git log --oneline -n 3
**Comment:** Naya Revert commit aur original commit dono log mein rehte hain.

### If a conflict occurs — resolve and stage the file.
    git add FILE
    git revert --continue
**Comment:** FILE ko resolved file name se replace karo. Revert cancel karne ke liye git revert --abort use karo.

## Expected output
Git Revert "original message" jaisa naya commit banata hai. Original commit delete nahi hota; uska effect reverse hota hai.

## Observation — paste your terminal output here

