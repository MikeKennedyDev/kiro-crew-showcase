---
name: review-checklist
description: Review a diff in rounds. Use when asked to review a branch before a pull request.
---
# Review checklist
1. Read the whole diff before commenting.
2. Check that each change has a test or a reason it needs none.
3. Look for secrets, personal paths and debug leftovers.
4. List findings as a numbered list, each with a file and one fix.
5. Round ends when open findings are 0. Both sides then sign off on the same commit.
