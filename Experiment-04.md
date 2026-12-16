# Experiment 4 — Clone a Remote Repository

## Aim
Clone a remote Git repository to a local machine/workspace.

## Definitions
- **Remote:** named connection to another repository, often hosted on GitHub.
- **Clone:** download a repository, its history and working files into a local folder.
- **origin:** usual name assigned to the source remote.
- **Remote-tracking branch:** local reference to the branch state last fetched from the remote.

## Procedure: command, then comment

### Step 1 — Open terminal and move to the parent folder where the clone should be saved.
    cd /workspaces
**Comment:** Codespaces mein /workspaces normally available hota hai. Agar manual machine par kar rahi ho, apna desired parent folder choose karo.

### Step 2 — Clone the repository using its URL.
    git clone https://github.com/USERNAME/REPOSITORY.git
**Comment:** URL ko actual accessible GitHub repository URL se replace karo. Clone target folder banata, history laata, origin set karta aur default branch checkout karta hai.

### Step 3 — Enter the new cloned folder.
    cd REPOSITORY
**Comment:** REPOSITORY ko clone se bane folder name se replace karo.

### Step 4 — Check the configured remote.
    git remote -v
**Comment:** Cloned source URL origin naam ke saath fetch/push ke liye listed hogi.

### Step 5 — List local and remote-tracking branches.
    git branch -a
**Comment:** Local branch aur remote-tracking branch names dikhte hain.

## Expected output
Clone ke dauran Git object transfer messages deta hai. Baad mein remote origin aur branches list hoti hain; object counts repository ke hisaab se badalte hain.

## Observation — paste your terminal output here

