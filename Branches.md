# Main branches

* `master`: This is the unstable, experimental branch for programmer work.
  * Updated as new source and content changes come in from programmers
* `promoted`: The main, relatively stable branch for creative work.
  * Updated biweekly with the latest stable code from `master` and as new content
    changes come in from creatives.
* `stable`: This is the stable branch for all playtesting purposes.
  * Updated as needed with the latest stable, quality code and content from `promoted`
* `release`: This is the release branch for public access.
  * Updated as needed with the latest stable, quality code and content from stable

# Developer branches

## Code branches

Programmers will actively branch off `master` to deploy new features and fixes.

These branches will be of the format `code/branch-name` for
new feature/fix branches.

The branches will be merged into `master` after a review by anyone, including at mobs, and a final approval coming from a programming team lead.

## Creative branches

Creatives will work on the `promoted` branch to add, modify or delete content.

Files will be locked on this branch as they are checked in.

# Engine updates

`master` will always have Unreal Engine 4 version association kept in sync to the our latest custom engine release.

The engine versions in `promoted`, `stable` and `release` will be updated with each new minor, major & release version updates.

# Hotfixes

Sometimes the `stable` or `release` branches have flaws that must be fixed
sooner than their update cycle allows. These fixes may be merged to all branches
through a branch of the format `hotfix/target-branch_branch-name` off of `stable`.