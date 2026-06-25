## Purpose

This page explains how module owners should participate in the weekly integration process.

The goal is to keep the `main` branch stable, functional, and up to date while allowing each module team to continue development in separate branches. The weekly integration process gives the team a predictable rhythm for submitting, reviewing, testing, and merging changes.

## Roles

### Module Owner

A module owner is responsible for the development and maintenance of a specific model module.

Module owners are expected to:

- Develop changes in a separate branch.
- Open pull requests when their changes are ready.
- Describe what changed and which model parts are affected.
- Test their module before requesting integration.
- Respond to review comments or integration issues.
- Help resolve conflicts involving their module.

### Integration and Release Coordinator

The Integration and Release Coordinator is responsible for organizing the weekly integration process.

The coordinator is expected to:

- Review pull request readiness.
- Check for conflicts with `main`.
- Coordinate communication between module owners.
- Merge approved pull requests.
- Run integration checks.
- Track unresolved issues and blockers.
- Send a weekly status update.

The coordinator does not replace module ownership. Module owners remain responsible for the correctness of their own module.

## Weekly Schedule

###   Thursday: Pull Request Submission Deadline

Module owners should submit pull requests before Thursday evening.

Pull requests submitted after the deadline may be moved to the following integration cycle unless they are urgent.

###  Friday Morning: Integration Window

The coordinator reviews submitted pull requests, checks whether they are ready, merges approved changes, and runs integration checks.

### Friday Afternoon: Weekly Status Update

The coordinator sends a short status update to the team summarizing:

- Pull requests merged.
- Pull requests still pending.
- Open issues or blockers.
- Current status of the `main` branch.
- Actions needed before the next integration cycle.

## Step‐by‐Step Guide for Requesting a Pull Request 

Check out the step-by-step guide that suits your workflow

* [Github with Desktop App](https://github.com/REALpostgrowth/REAL_Documentation/wiki/Step%E2%80%90by%E2%80%90Step-Guide-for-Requesting-a-Pull-Request-Using-GitHub-Desktop)
* [Github command line](https://github.com/REALpostgrowth/REAL_Documentation/wiki/Step%E2%80%90by%E2%80%90Step-Guide-for-Requesting-a-Pull-Request-using-command-line)


## Pull Request Readiness Checklist
Before marking a pull request as `ready-for-integration`, confirm that:

* The branch is up to date with main.
* The model or module runs locally.
* Relevant tests or manual checks have passed.
* Expected outputs are generated.
* Changed inputs, outputs, or assumptions are documented.
* The pull request description is complete.
* Related issues are linked.
* No temporary files, cache files, or unnecessary generated files are included.
* Known limitations are clearly described.

## Definition of Done
A module contribution is considered ready to merge when:
* The code executes successfully.
* The relevant module owner has tested the change.
* Documentation has been updated where needed.
* The pull request has been reviewed where possible.
* Any requested changes have been addressed.
* Integration checks do not reveal blocking issues.
* The coordinator confirms that `main` will remain stable after merge.

## Warning: Changes Outside Your Module or Core Files

Module owners should normally modify only the files related to their own module.

If your pull request modifies files outside your module, or modifies shared/core model files, you must mention this clearly in the pull request description and notify Juliana before the pull request is merged.

Core/shared files include, for example:

```text
scripts/scenario_runner.py
scripts/model_runner.py
scripts/data_prepper/
```

Changes to these files may affect several modules at the same time. They can create conflicts, change model execution, or affect outputs from other modules.

### When This Warning Applies
This warning applies if you:
* Modify another module owner's files.
* Modify shared/core model files.
* Change files used by several modules.
* Change input/output formats used by other modules.
* Change the execution order of modules.
* Change assumptions that affect more than one module.
### What You Should Do
If your changes affect another module or core/shared files:
* Mention it clearly in the pull request description.
* Add Juliana as reviewer or notify her directly.
* Explain why the shared file had to be changed.
* List which modules may be affected.
* Wait for confirmation before the pull request is merged.

## Monday Update Recommendation
If your work modifies shared/core files or files outside your module, and other pull requests were merged during the Friday integration window, it is recommended to wait until Monday, update your feature branch from the latest main, test again, and then request integration.
This reduces the risk of merging outdated code or accidentally undoing recent integration work.

> [!IMPORTANT]
> A pull request does not usually overwrite unrelated files.However, a pull request can create problems if it includes an older version of a file that was recently changed in main, or if it modifies shared files without being updated first. For this reason, always update your branch from main before requesting integration, especially when working on shared/core files. 
>* If you only modify your own module: normal weekly PR process.
>* If you modify someone else’s module or core/shared files: notify Juliana and update from main before requesting integration.
>* If core/shared files changed during Friday integration: wait until Monday, update your branch, test again, then open or refresh the PR.



## Weekly Status Update Template

Every friday a Weekly Status Update Template will be send out inluding the following information: 

```bash
# Weekly Integration Update

## Main Branch Status

Stable / Stable with known issues / Blocked

## Merged This Week

- PR #...

## Pending Pull Requests

- PR #...: awaiting fixes
- PR #...: awaiting review
- PR #...: blocked by conflict

## Open Issues and Blockers

- Issue #...: responsible person, current status

## Integration Notes

- Main changes in model behavior
- Affected modules or outputs
- Scenarios that should be checked by module owners

## Actions for Next Week

- ...
```


