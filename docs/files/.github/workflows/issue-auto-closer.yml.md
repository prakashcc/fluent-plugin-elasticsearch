# Issue Auto-Closer Workflow

## Purpose
Automatically closes GitHub issues that don't follow the repository's issue template format by checking for specific required sections.

## Configuration

### Trigger
- **Event**: `issues` (runs on issue creation/update)

### Job: `autoclose`
- **Runs on**: `ubuntu-latest`
- **Action**: `roots/issue-closer-action@v1.2`

### Parameters
- `repo-token`: GitHub authentication token (auto-provided)
- `issue-close-message`: Notification sent to issue author
- `issue-pattern`: Regex pattern matching required template sections:
  - "Problem"
  - "Expected Behavior or What you need to ask"
  - "Using Fluentd and ES plugin versions"
  - "Is your feature request related to a problem? Please describe"
  - "Describe the solution you'd like"
  - "Describe alternatives you've considered"

## Behavior
Issues **missing** any of the template sections will be automatically closed with a comment mentioning the issue author.

## Dependencies
- `roots/issue-closer-action@v1.2` - Third-party GitHub Action for automated issue management