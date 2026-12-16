# Experiment 6 — Merge with a Custom Commit Message

## Aim
Merge feature-branch into master while providing a custom commit message for the merge.

## Definitions
- **Common ancestor:** commit from which two diverged branches started.
- **Three-way merge:** Git uses the two branch tips and common ancestor to combine work.
- **Merge commit:** join commit with both branch histories as parents.
- **Fast-forward:** pointer advances without a merge commit.

## Procedure: command, then comment

### Step 1 — Switch to the receiving branch, master.
    git checkout master
**Comment:** Merge hamesha current branch mein hota hai. Agar tumhari branch ka naam main hai, master ko main se replace karo.

### Step 2 — Merge feature-branch and supply a message.
    git merge feature-branch -m "Merge feature into master"
**Comment:** feature-branch current master mein merge hoti hai. -m custom commit message deta hai, lekin message tabhi commit par aata hai jab merge commit create ho.

### Step 3 — Inspect the latest history graph.
    git log --oneline --graph -n 4
**Comment:** Join shape wala graph merge commit aur dono development lines dikhata hai.

### Optional — Force creation of a merge commit.
    git merge --no-ff feature-branch -m "Merge feature into master"
**Comment:** Manual note ke mutabik, agar fast-forward possible ho to Git -m message ko use nahi karega. --no-ff merge commit banata hai, taaki custom message record ho. Sirf ek merge command chalana.

## Expected output
Manual sample mein merge strategy, changed-file summary aur log graph mein custom message wala merge commit aata hai. Hashes aur file counts badal sakte hain.

## Observation — paste your terminal output here

