# Experiment 10 — Filter Commits by Author and Date

## Aim
Display commits by author JohnDoe between January 1, 2025 and December 31, 2025.

## Definitions
- **Author filter:** commits ko recorded author name/email pattern se select karta hai.
- **since/after:** lower date boundary.
- **until/before:** upper date boundary.
- **--oneline:** har commit ko short hash aur subject ki ek line mein dikhata hai.

## Procedure: command, then comment

### Step 1 — Run the manual-style author/date filter.
    git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31" --oneline
**Comment:** Command author JohnDoe aur diye date range se match karne wali commits list karti hai. JohnDoe ko repository mein recorded author pattern se badlo.

### Step 2 — Include the entire final day of 2025 if needed.
    git log --author="JohnDoe" --since="2025-01-01" --before="2026-01-01" --oneline
**Comment:** Manual note kehta hai --until date ko us din ke start ki tarah interpret kiya ja sakta hai. Isliye before 2026-01-01 poora Dec 31 include karne ke liye safer upper bound hai.

## Expected output
Matching author/date commits newest-first one-line format mein aati hain. Matching commits na hon to list blank ho sakti hai.

## Observation — paste your terminal output here

