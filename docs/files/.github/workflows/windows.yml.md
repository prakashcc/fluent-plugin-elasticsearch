# Windows Testing Workflow

## Purpose
GitHub Actions workflow for running unit tests on Windows platforms across multiple Ruby versions.

## Workflow Configuration

### Triggers
- `push` - Runs on any push to the repository
- `pull_request` - Runs on pull request events

### Permissions
- `contents: read` - Read-only access to repository contents

## Jobs

### `ruby-versions`
Dynamically determines Ruby versions to test against:
- Uses reusable workflow from `ruby/actions`
- Engine: CRuby
- Minimum version: 3.2

### `build`
Main testing job that:
- Depends on `ruby-versions` job
- Runs on `windows-latest`
- Tests multiple Ruby versions (excludes `head`)
- Executes unit tests via Rake

## Steps
1. **Checkout code** - `actions/checkout@v6`
2. **Setup Ruby** - `ruby/setup-ruby@v1` with matrix version
3. **Unit testing** - Installs bundler/rake, dependencies, and runs tests

## Usage Example
Automatically triggered on push/PR. Manual workflow dispatch not configured.

```yaml
# Tests run automatically on:
git push origin main
# or when opening a pull request
```

## Dependencies
- **Actions**: `actions/checkout@v6`, `ruby/setup-ruby@v1`, `ruby/actions/.github/workflows/ruby_versions.yml@master`
- **Ruby gems**: bundler, rake (installed during workflow)
- **Test command**: `bundle exec rake test`