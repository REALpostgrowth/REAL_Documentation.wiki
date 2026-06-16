## Purpose

The `main` branch is the stable branch of the repository.

It should always contain the most reliable version of the model. For this reason, `main` is protected with repository rules. These rules prevent accidental changes, require pull requests, and make sure changes are reviewed before they become part of the stable model.

## Protected Branch

The protected branch is:

```text
main
```

## What This Means
No one should work directly on main.
All development should happen in a separate branch. When the work is ready, the developer opens a pull request into main.
This allows the team to:
* Review changes before they are merged.
* Discuss possible problems.
* Check that the model still runs.
* Track why each change was made.
* Keep main stable for everyone.

