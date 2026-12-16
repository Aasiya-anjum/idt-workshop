# Experiment 7 — Git Tags and Releases

## Aim
Create a lightweight Git tag named v1.0 for a commit in the local repository.

## Definitions
- **Tag:** fixed human-readable name pointing to a particular commit.
- **Lightweight tag:** simple commit label without separate tagger/message metadata.
- **Annotated tag:** tag object storing tagger, date and message.

## Procedure: command, then comment

### Step 1 — Create lightweight tag v1.0 for the current commit.
    git tag v1.0
**Comment:** Tag current HEAD commit ko point karega; lightweight tag mein apna message nahi hota.

### Step 2 — List existing tags.
    git tag
**Comment:** v1.0 tag list mein dikhni chahiye.

### Step 3 — Inspect the commit marked by the tag.
    git show v1.0
**Comment:** Tagged commit ki details aur changes display hoti hain.

### Optional — Push the tag to origin.
    git push origin v1.0
**Comment:** Tags ordinary git push se by default publish nahi hote. Is command se named tag remote par bhejte hain.

## Expected output
Tag list v1.0 dikhati hai; git show us tag ke commit ko display karta hai. Commit ID/details repository par depend karte hain.

## Observation — paste your terminal output here

