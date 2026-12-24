# Git Workflow

## Branching Strategy

OluBitsFinOps uses a lightweight feature-branch workflow.

The `main` branch represents the stable integration branch. Normal development work should not be committed directly to `main`.

Development work should be performed in short-lived branches created from `main`.

## Branch Naming Convention

Branches should follow this pattern:

feature/<work-item-id>-<short-description>

fix/<work-item-id>-<short-description>

docs/<work-item-id>-<short-description>

Examples:

feature/17-create-solution-structure

feature/24-add-customer-endpoint

fix/38-correct-transfer-validation

docs/12-update-architecture

Branch names should be:

- lowercase
- hyphen-separated
- concise
- traceable to an Azure DevOps work item

## Pull Request Strategy

Changes should be integrated into `main` through Pull Requests.

Pull Requests should:

- have a clear title
- reference the related Azure DevOps work item
- describe the purpose of the change
- include only related changes
- pass required build and test checks when CI is available
- be reviewed before merging

## Pull Request Naming

Pull Request titles should include the Azure DevOps work-item ID.

Example:

[17] Create solution structure

## Merge Strategy

After approval and successful checks, the Pull Request can be merged into `main`.

Merged feature branches should be deleted after the work is completed.

## Repository Bootstrap Exception

The initial repository bootstrap commit was committed directly to `main` because the repository was empty and did not yet have a baseline commit.

After the initial bootstrap, normal development should follow the feature-branch and Pull Request workflow.

## End-to-End Development Workflow

Azure Boards is used for work planning, tracking,
acceptance criteria and completion.

GitHub is used for source control, code review
and integration.

The standard development workflow is:

1. Select a work item from Azure Boards.
2. Review its requirements and acceptance criteria.
3. Assign the work item and update its state to Active.
4. Synchronise the local main branch.
5. Create a work-item-specific branch.
6. Implement the required changes.
7. Build, test and verify changes as applicable.
8. Commit and push the changes.
9. Create and review a Pull Request.
10. Squash and merge into main.
11. Synchronise the local repository and clean up branches.
12. Verify the acceptance criteria and close the work item.

Development must follow the architectural boundaries
and conventions defined in:

- [Application Architecture](architecture.md)
- [Project Structure](project-structure.md)