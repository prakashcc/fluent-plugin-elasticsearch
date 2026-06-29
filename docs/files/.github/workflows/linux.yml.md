# Linux CI Workflow Documentation

## Purpose
GitHub Actions workflow for running automated tests on Ubuntu Linux across multiple Ruby versions.

## Workflow Configuration

### Triggers
- `push` - Runs on all push events
- `pull_request` - Runs on all pull request events

### Permissions
- `contents: read` - Read-only access to repository contents

## Jobs

### `ruby-versions`
Dynamically determines Ruby versions to test against.

**Configuration:**
- Uses: `ruby/actions/.github/workflows/ruby_versions.yml@master`
- Engine: `cruby` (standard Ruby implementation)
- Minimum version: `3.2`

### `build`
Executes unit tests across Ruby version matrix.

**Strategy:**
- OS: `ubuntu-latest`
- Ruby versions: Dynamic (from `ruby-versions` job output)
- Excludes: `head` version
- Fail-fast: Disabled (continues testing other versions on failure)

**Steps:**
1. Checkout repository (`actions/checkout@v6`)
2. Setup Ruby environment (`ruby/setup-ruby@v1`)
3. Install dependencies and run tests

## Dependencies

### GitHub Actions
- `actions/checkout@v6` - Repository checkout
- `ruby/setup-ruby@v1` - Ruby environment setup
- `ruby/actions/.github/workflows/ruby_versions.yml@master` - Ruby version matrix

### Ruby Gems
- `bundler` - Dependency management
- `rake` - Task automation

## Usage Example

This workflow runs automatically on push/PR. Manual trigger example:

```bash
# Trigger via push
git push origin feature-branch

# Workflow executes:
# 1. Determines Ruby versions (3.2+)
# 2. Installs bundler and rake
# 3. Runs: bundle install --jobs 4 --retry 3
# 4. Executes: bundle exec rake test
```