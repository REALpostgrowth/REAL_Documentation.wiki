## Purpose

The `main` branch is the stable branch of the repository.

It should always contain the most reliable version of the model. For this reason, `main` is protected with repository rules. These rules prevent accidental changes, require pull requests, and make sure changes are reviewed before they become part of the stable model.

## Protected Branch

The protected branch is:

```text
main
```

## What This Means
No one should work directly on `main`.
All development should happen in a separate branch. When the work is ready, the developer opens a pull request into main.
This allows the team to:
* Review changes before they are merged.
* Discuss possible problems.
* Check that the model still runs.
* Track why each change was made.
* Keep `main` stable for everyone.

## Active Protection Rules
The following rules are active for the `main` branch.

### 1. Pull Requests Are Required Before Merging
All changes to `main` must go through a pull request.
This means developers cannot normally push changes directly into main. Instead, they must:
* Create or use a development branch.
* Commit their changes to that branch.
* Push the branch to GitHub.
* Update from the main (and deal with eventual conflicts)
* Open a pull request from their branch into main.

**What This Means**
A pull request creates a review space before the change enters main.
It allows the team to see:
* Which files changed.
* Why the change was made.
* Which module is affected.
* Whether there are conflicts.
* Whether the change has been reviewed.
### 2. At Least One Approval Is Required
A pull request must receive at least one approval before it can be merged into main.

**What This Means**
At least one other person must review and approve the pull request.
This helps reduce mistakes because changes are checked before becoming part of the stable model.
The reviewer should check:
* Whether the change is understandable.
* Whether the affected module is clear.
* Whether the pull request description is complete.
* Whether the change seems safe to merge.
* Whether more testing or clarification is needed.
### 3. Review Conversations Must Be Resolved
All review conversations must be resolved before the pull request can be merged.
**What This Means**
If someone comments on a pull request with a question, concern, or requested change, that conversation must be addressed before merging.
A conversation can be resolved when:
* The requested change has been made.
* The question has been answered.
* The reviewer agrees that the issue is no longer blocking.
* The team decides the concern can be handled later and documents it.
* This prevents unresolved comments from being ignored.
### 4. Force Pushes Are Blocked
Force pushes to main are blocked.
**What This Means**
A force push rewrites Git history. This can remove commits or change the history that other people already have on their computers.
Blocking force pushes protects the history of `main`.
This helps ensure that:
* The history of main remains clear.
* Commits are not accidentally removed.
* Other developers do not lose track of changes.
* The repository remains easier to debug.
### 5. Deletion of main Is Blocked
The main branch cannot be deleted.
**What This Means**
This prevents accidental deletion of the stable branch.
Since `main` is the central branch of the repository, deleting it would disrupt the whole team. This rule protects against that risk.
### 6. Direct Pushes to main Are Restricted
Direct pushes to main are restricted.
**What This Means**
Developers should not push commits directly to main.
Instead, changes should enter `main` through pull requests.
This protects the repository by making sure every change has:
* A visible pull request.
* A description.
* A review.
* A clear merge record.
