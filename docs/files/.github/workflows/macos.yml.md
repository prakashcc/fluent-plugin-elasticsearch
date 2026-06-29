# macOS.yml

## Purpose
GitHub Actions workflow that runs automated unit tests for the project on macOS operating systems across multiple Ruby versions.

## Workflow Configuration

### Triggers
- `push` - Runs on code pushes
- `pull_request` - Runs on pull request events

### Permissions
- `contents: read` - Read-only access to repository contents

## Jobs

### `ruby-versions`
Retrieves supported Ruby versions for testing using a reusable workflow.

**Configuration:**
- Uses: `ruby/actions/.github/workflows/ruby_versions.yml@master`
- Engine: `cruby` (standard Ruby implementation)
- Min Version: `3.2`

### `build`
Executes unit tests across Ruby version matrix.

**Matrix Strategy:**
- Ruby versions: Dynamically loaded from `ruby-versions` job output
- OS: `macOS-latest`
- Excludes: `head` (development) Ruby version
- Fail-fast: Disabled (all combinations run even if one fails)

**Steps:**
1. Checkout repository code
2. Setup Ruby environment with specified version
3. Install dependencies and run tests:
   - Install bundler and rake gems
   - Run `bundle install` (4 parallel jobs, 3 retries)
   - Execute `bundle exec rake test`

## Dependencies
- `actions/checkout@v6`
- `ruby/setup-ruby@v1`
- `ruby/actions` (reusable workflows)

## Usage
Automatically runs on push/PR. No manual configuration needed.