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
- ## Commit Message Conventions

OluBitsFinOps follows a lightweight commit-message convention
to maintain a clear and understandable repository history.

Commit messages should follow this format:

`<type>: <short-description>`

Supported commit types include:

- `feat`: Introduces new functionality.
- `fix`: Corrects a defect.
- `docs`: Updates documentation.
- `refactor`: Restructures code without changing its behaviour.
- `test`: Adds or updates automated tests.
- `chore`: Performs routine maintenance or project configuration.
- `ci`: Updates continuous integration or deployment pipelines.
- `build`: Updates the build system or dependencies.

Examples of valid commit messages:

- `feat: add expense recording endpoint`
- `fix: correct transaction amount validation`
- `docs: document application architecture`
- `refactor: simplify expense validation logic`
- `test: add expense service unit tests`
- `chore: configure solution projects`
- `ci: configure Azure build pipeline`

Commit messages should:

- Clearly describe the purpose of the change.
- Use concise and meaningful descriptions.
- Use an imperative verb such as add, fix or update.
- Avoid vague descriptions such as update, changes or fix stuff.

## Commit Size and Scope

Each commit should represent a logical and meaningful change.

Developers should:

- Keep commits focused on a single purpose.
- Avoid combining unrelated changes in one commit.
- Review staged changes before committing.
- Avoid committing secrets or sensitive configuration.
- Ensure changes are buildable and tested where applicable.

Commits must follow the branching and Pull Request conventions
defined in this document.