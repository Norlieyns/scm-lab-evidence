# Session 2 Reflection 

## Question 1. How   do issues and pull requests  together  support change control?

An issue captures the reason a change is needed along with its acceptance criteria, whereas a pull request puts forward the actual change and includes the review. In my case, issue #1 outlined the traceability template, and pull request #2 held the file, my review comment and the merge. Since the pull request description included "Closes #1", GitHub connected the two and closed the issue automatically once I merged. Combined, they provide a clear chain running from the reason through the change and review to the result.

## Question 2. Why did the conflict in Part 4, and how could a team reduce   such conflicts?

The conflict arose because branch-a and branch-b both began from the same commit and altered the same line of conflict-demo.md in different ways, one to "staging" and one to "production". When both branches edit the same line, Git cannot tell which value is correct, so it halted the merge and I had to pick the final content. A team can cut down on conflicts by pulling the latest main before starting work, keeping branches small and short-lived, and agreeing on who is working on which file. Merging frequently also helps, since branches left apart for longer are more likely to overlap.

## Question 3. What would be lost if people merged straight into main without a pull request?

There would be no independent review, so errors could reach main with no one checking them against the requirements. The reason behind the change would go unrecorded, since there would be no link to an issue and no discussion. Tracing or undoing a change later would also be harder, and main could break without warning. A pull request keeps main stable and leaves a record of who proposed, reviewed and approved each change.