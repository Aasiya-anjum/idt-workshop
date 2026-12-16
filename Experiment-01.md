# Experiment 1 — Setting Up and Basic Commands

## Aim
Initialize a Git repository in a directory, create a file, stage it, and commit it with a suitable message.

## Definitions
- **Repository:** project directory whose history and Git settings are stored in .git.
- **Working directory:** the files currently being edited.
- **Untracked file:** a new file Git has not yet been asked to track.
- **Staging area/index:** the draft of the next commit.
- **Commit:** a saved snapshot with an author and message.

## Procedure: command, then comment

### Step 1 — Open the terminal and go to the directory for the new practice repository.
    mkdir -p /tmp/exp1
    cd /tmp/exp1
**Comment:** Codespaces ka root already Git repository hai. Is separate temporary folder se manual ka fresh-repository demonstration hoga aur prep repository ke andar nested .git nahi banegi.

### Step 2 — Initialize Git in this folder.
    git init
**Comment:** Git current directory ko repository banata hai aur .git metadata folder create karta hai. Pehli baar run karne par initialized repository ka message aayega.

### Step 3 — Create the file. Manual ka my_file.txt tumhari request ke mutabik Aasiya.txt hai.
    echo "My first Git file" > Aasiya.txt
**Comment:** Yeh file working directory mein banti hai. Abhi Git ise track nahi kar raha.

### Step 4 — Check the file state.
    git status
**Comment:** Aasiya.txt Untracked files ke neeche dikhni chahiye.

### Step 5 — Add the file to the staging area.
    git add Aasiya.txt
**Comment:** Git file ka current content next commit ke liye stage karta hai.

### Step 6 — Check that it is staged.
    git status
**Comment:** Ab Aasiya.txt Changes to be committed ke neeche new file ke roop mein dikhni chahiye.

### Step 7 — Commit the staged file.
    git commit -m "Add Aasiya.txt"
**Comment:** Staged snapshot repository history mein save hota hai. -m ke baad commit message aata hai.

### Step 8 — View the new commit.
    git log --oneline
**Comment:** Naya root commit short hash aur message ke saath dikhega. Hash har run mein alag hota hai.

## Expected output
Pehle status mein file untracked, add ke baad staged, aur commit ke baad ek root commit dikhna chahiye. Git versions ke hisaab se exact wording badal sakti hai.

## Observation — paste your terminal output here

