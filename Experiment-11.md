# Experiment 11 — Display the Last Five Commits

## Aim
Display the last five commits in the repository history.

## Definitions
- **History:** commits reached by following parent links from current HEAD.
- **HEAD:** current checked-out branch/commit.
- **-n 5:** log output ko paanch commits tak limit karta hai.
- **Pager:** terminal viewer for longer output; q press karne se exit hota hai.

## Procedure: command, then comment

### Step 1 — Display the latest five commits with full details.
    git log -n 5
**Comment:** Current commit se parent history backwards walk hoti hai. Sabse naya commit pehle aata hai. Paanch se kam commits hon to jitne available hain utne hi dikhte hain.

### Step 2 — Optional compact view.
    git log --oneline -n 5
**Comment:** Har commit ka short hash aur subject ek line mein dikhata hai. Pager se bahar aane ke liye q dabao.

## Expected output
Up to five commits newest-first. Full view mein ID, author, date aur message hote hain.

## Observation — paste your terminal output here

