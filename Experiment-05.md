# Experiment 5 — Fetch and Rebase

## Aim
Fetch the latest changes from a remote repository and rebase the local branch onto the updated remote branch.

## Definitions
- **Fetch:** remote commits/refs download karta hai, par current working files ko integrate nahi karta.
- **Remote-tracking branch:** fetched remote state ka local reference, jaise origin/master.
- **Rebase:** local commits ko naye base commit ke upar dobara replay karta hai.
- **Conflict:** jab Git changes ko automatically combine/replay nahi kar pata.

## Procedure: command, then comment

### Step 1 — Switch to the local branch you want to update.
    git checkout master
**Comment:** Manual master use karta hai. Agar repository mein branch main hai, master ko main se badlo.

### Step 2 — Fetch the latest remote changes.
    git fetch origin
**Comment:** origin se commits aur refs download honge. Is step par working directory merge nahi hoti.

### Step 3 — Inspect branch status.
    git status
**Comment:** Local aur remote-tracking branches diverged hain ya nahi, status bata sakta hai.

### Step 4 — Replay local commits on top of fetched remote branch.
    git rebase origin/master
**Comment:** Local commits fetched origin/master ke upar replay hote hain. Agar branch main hai, origin/main use karo. Replayed commits ke hashes naye honge.

### Step 5 — If a conflict occurs, edit the file and stage the resolution.
    git add FILE
**Comment:** FILE ko resolved file name se replace karo. Conflict markers remove karke file save karne ke baad stage karo.

### Step 6 — Continue the rebase after resolving conflicts.
    git rebase --continue
**Comment:** Git remaining local commits ko replay karna continue karta hai.

### Step 7 — Verify the resulting history.
    git log --oneline --graph
**Comment:** Updated commit graph dikhata hai. Rebase cancel karna ho to git rebase --abort use karo.

## Expected output
Fetch remote update report karta hai; successful rebase branch update message deta hai. Graph mein local commits updated remote tip ke upar dikhte hain. Manual ke sample ke hashes sirf examples hain.

## Observation — paste your terminal output here

