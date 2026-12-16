# Experiment 9 — View Details of a Specific Commit

## Aim
Display the details of a specified commit, including author, date, message and changes.

## Definitions
- **Commit ID/hash:** identifier of a commit; a unique leading part can often identify it.
- **git show:** commit metadata ke saath uske changes/diff dikhata hai.
- **git log:** commit history entries dikhata hai.

## Procedure: command, then comment

### Step 1 — Display full details of the specified commit.
    git show COMMIT-ID
**Comment:** COMMIT-ID ko question mein diye gaye actual commit ID se replace karo. Output mein author, date, message aur diff aata hai.

### Step 2 — Display only one log entry for that commit.
    git log -n 1 COMMIT-ID
**Comment:** -n 1 ek hi commit ki log information dikhata hai; full diff nahi.

### Optional — Show a summary of changed files.
    git show --stat COMMIT-ID
**Comment:** Full line-by-line diff ki jagah changed files aur insertions/deletions ka summary deta hai.

## Expected output
Output commit ID aur author/date/message batata hai. git show mein change ka diff bhi hota hai; exact data selected commit par depend karta hai.

## Observation — paste your terminal output here

