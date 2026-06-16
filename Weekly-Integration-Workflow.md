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

* [Github with command line](https://github.com/REALpostgrowth/REAL_Documentation/wiki/Step%E2%80%90by%E2%80%90Step-Guide-for-Requesting-a-Pull-Request-Using-GitHub-Desktop)
* [Github Desktop App](https://github.com/REALpostgrowth/REAL_Documentation/wiki/Step%E2%80%90by%E2%80%90Step-Guide-for-Requesting-a-Pull-Request-using-command-line)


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


