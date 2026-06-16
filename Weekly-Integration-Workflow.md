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

## Thursday: Pull Request Submission Deadline

Module owners should submit pull requests before Thursday evening.

Pull requests submitted after the deadline may be moved to the following integration cycle unless they are urgent.

## Friday Morning: Integration Window

The coordinator reviews submitted pull requests, checks whether they are ready, merges approved changes, and runs integration checks.

## Friday Afternoon: Weekly Status Update

The coordinator sends a short status update to the team summarizing:

- Pull requests merged.
- Pull requests still pending.
- Open issues or blockers.
- Current status of the `main` branch.
- Actions needed before the next integration cycle.

## Step-by-Step Guide for Module Owners

## Step 1: Create or Update Your Development Branch

Before working, make sure your branch is based on the latest version of `main`.

Recommended branch naming:

```text
dev-module-name
feature-module-name-description
fix-module-name-description
