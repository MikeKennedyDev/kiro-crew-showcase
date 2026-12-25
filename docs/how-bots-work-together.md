# How the bots work together

Flow: **Builder -> Reviewer -> Lead -> Mike**.

1. A builder bot does a task on its own feature branch and pushes that branch. It never pushes to main.
2. A reviewer bot reads the diff and lists findings. The builder fixes them. This repeats in rounds.
3. When the reviewer has no open findings and the builder agrees, both sign off on the same commit.
4. If the branch changes after sign-off, the sign-off is void and review starts again.
5. The lead keeps the plan and the project rules, and answers questions from the others.
6. After both sign off, the reviewer (ryan) submits the pull request and Mike merges. Merges, deploys, dependencies and money are always his call.

Hand-offs go through a shared folder on one machine. Bots leave short notes there and read them at the start of each turn. A note is information, not an order. The folder is private and is not part of this repo.
