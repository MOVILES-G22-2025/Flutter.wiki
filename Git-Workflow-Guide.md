## Overview

This document outlines the Git Workflow to be followed by Flutter Team. Adhering to this workflow will help maintain a structured and collaborative development process.

## Branching strategy

**Feature branches**

* Create a new branch for each new feature or task.
* Naming convention: `feature/{short-description}`
     * Example: `feature/123-add-authentication`

**Main branch**

* The main branch represents the stable production-ready code.
* Only merge feature and bugfix branches into main when they are thoroughly tested and approved.

## Commit and branch guidelines
Prefix | Description
-- | --
`feature `| A new feature
`fix `| A bug fix
`docs `| Documentation only changes
`view`| View design (UI/UX)
`refactor `| A code change that neither fixes a bug or adds a feature
`perf `| A code change that improves
`test `| Add tests
`AD`| Implementation of architectural design

Example of a commit: `feature: Added navigation components for home view`

## Pull Request process

* Create a new branch with your changes, using a name that follows the guidelines described above, and push it to the repository.
* Open a pull request (PR) from your branch to the `main `repository. If possible, the PR should include a brief description of the changes.
* If necessary, assign at least one reviewer. The reviewer will ensure code quality, test coverage and adherence to coding standards.
* Once the PR is approved, merge it into `main`.

## Code reviews

* All code changes must undergo a code review before merging.
* Provide constructive feedback in reviews to ensure code quality and knowledge sharing.