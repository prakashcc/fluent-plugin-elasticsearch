# History.md Documentation

## Purpose
This is a changelog file that tracks version history, features, bug fixes, and improvements for the `fluent-plugin-elasticsearch` project. It documents changes from version 4.0.2 through 6.0.0 (and unreleased versions).

## Structure
- Organized in reverse chronological order (newest first)
- Each version entry contains:
  - Version number (semantic versioning)
  - List of changes with PR/issue references (#xxx)
  - Categories include: bug fixes, features, documentation updates, dependency changes

## Key Version Highlights

### Major Versions
- **6.0.0**: ES9 compatibility (Content-Type/Accept headers)
- **5.0.0**: Elasticsearch Data Stream support
- **4.x**: ILM (Index Lifecycle Management), template improvements

### Notable Features
- Data stream support with various enhancements (5.x)
- ILM policy management
- Compression support
- IPv6 address handling
- Cloud ID/auth settings
- Multiple template loading
- Retry mechanisms

## Dependencies
Referenced technologies/libraries:
- `faraday` (HTTP client, migrated v1 → v2)
- `elasticsearch-ruby` (ES client library)
- `msgpack` (serialization)
- `Oj` (JSON serializer)
- GitHub Actions (CI/CD)

## Usage
Developers and users reference this file to:
- Track breaking changes between versions
- Understand new features and deprecations
- Find relevant PR/issue numbers for detailed information
- Plan upgrades and compatibility requirements

## Example Entry Format
```markdown
### [version]
- Brief description of change (#PR_number)
```