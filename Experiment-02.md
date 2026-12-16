# Experiment 2 — Creating and Managing Branches

## Aim
Create a branch named feature-branch, switch to master, and merge feature-branch into master.

## Definitions
- **Branch:** movable pointer to a commit; it lets work continue separately.
- **HEAD:** identifies the currently checked-out branch/commit.
- **Merge:** combines another branch's work into the branch currently checked out.
- **Fast-forward:** Git advances the target pointer when it has no unique commits of its own.

## Procedure: command, then comment

### Step 1 — Check that the starting branch is master.
    git branch
**Comment:** Asterisk current branch batata hai. Agar branch main hai, manual ke master ki jagah neeche main use karo.

### Step 2 — Create feature-branch and switch to it.
    git checkout -b feature-branch
**Comment:** -b ek hi command mein branch create aur checkout karta hai.

### Step 3 — Make a sample change on feature-branch.
    echo "Feature branch work" > feature.txt
**Comment:** Yeh naya sample file branch ke working directory mein banata hai.

### Step 4 — Stage the change.
    git add feature.txt
**Comment:** File next commit ke liye select hoti hai.

### Step 5 — Commit the feature work.
    git commit -m "Add feature branch work"
**Comment:** Feature-branch par ek commit create hota hai.

### Step 6 — Switch back to master.
    git checkout master
**Comment:** Ab merge ka target branch current branch hai. Agar branch ka naam main hai, command mein main likho.

### Step 7 — Merge feature-branch into the current branch.
    git merge feature-branch
**Comment:** Feature branch ke changes master mein integrate hote hain. Agar master aage nahi badha, Git fast-forward kar sakta hai.

### Step 8 — List branches.
    git branch
**Comment:** Dono branch names dikhte hain; asterisk master ko mark karta hai.

## Expected output
Branch switch messages, merge summary (manual sample mein Fast-forward), aur branch list dikhegi. Hashes/file counts tumhare changes ke hisaab se vary karte hain.

## Observation — paste your terminal output here

