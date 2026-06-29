# dependabot.yml

## Purpose
Configures Dependabot to automatically check for and create pull requests for outdated GitHub Actions dependencies in the repository.

## Configuration

### Updates
- **Package Ecosystem**: `github-actions`
- **Directory**: `/` (root directory)
- **Schedule**: Weekly updates

## Behavior
Dependabot will:
- Scan GitHub Actions workflow files in the repository
- Check for newer versions of actions used
- Automatically create pull requests weekly to update outdated actions
- Help maintain security and access latest features

## Dependencies
- GitHub Dependabot (built-in GitHub feature)
- No external dependencies required

## Usage
This configuration file is automatically detected and used by GitHub. No manual intervention needed once merged to the default branch.