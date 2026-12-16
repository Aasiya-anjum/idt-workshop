# Experiment 8 — Cherry-pick a Range of Commits

## Aim
Cherry-pick a range of commits from source-branch to the current branch.

## Definitions
- **Cherry-pick:** selected commit changes ko current branch par naye commit(s) ke roop mein apply karta hai.
- **A..B range:** B se reachable commits leta hai jo A se reachable nahi; A exclude hota hai.
- **A^..B range:** A ke parent se start karta hai, isliye A include hota hai.
- **Current branch:** jis branch par HEAD hai; cherry-picked commits yahin bante hain.

## Procedure: command, then comment

### Step 1 — Inspect commits on source-branch.
    git log --oneline source-branch
**Comment:** Is list se range ke start aur end commit IDs identify karo.

### Step 2 — Switch to the branch where the changes should be copied.
    git checkout master
**Comment:** Manual sample destination master hai. Actual current branch destination bhi ho sakta hai.

### Step 3 — Cherry-pick a range including the start commit.
    git cherry-pick START-COMMIT^..END-COMMIT
**Comment:** START-COMMIT aur uske baad ke commits, END-COMMIT tak, current branch par chronological order mein replay hote hain. IDs ko real short/long commit hashes se badlo.

### Step 4 — Check the new history.
    git log --oneline -n 5
**Comment:** Cherry-picked commits current branch ke tip par naye hashes ke saath dikhne chahiye; source branch unchanged rahegi.

### If a conflict occurs — stage the resolved file, then continue.
    git add FILE
    git cherry-pick --continue
**Comment:** FILE ko resolved file name se badlo. Cancel karne ke liye git cherry-pick --abort use karo.

## Expected output
Git har commit apply hone ka message deta hai. Har picked change current branch par new commit banata hai; original commits source-branch par rehte hain.




or try this from 1st 

git checkout -b source-branch

echo "First selected change" > first.txt

git add first.txt

git commit -m "First selected change"

START=$(git rev-parse HEAD)

echo "Second selected change" > second.txt

git add second.txt

git commit -m "Second selected change"

END=$(git rev-parse HEAD)

git log --oneline source-branch

git checkout main

git cherry-pick "$START^..$END"

git log --oneline --graph -n 6


## Observation — paste your terminal output here

## Windows Command Prompt note
CMD mein caret escape character hai; range ko quote karo ya caret double karo. PowerShell/Git Bash mein single caret form generally kaam karta hai.

