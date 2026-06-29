# PULL_REQUEST_TEMPLATE.md Documentation

## Purpose
Provides a standardized checklist template for pull requests to ensure consistency and quality control in the contribution process.

## Content Structure

### Checklist Items
- **tests added** - Confirms new tests cover the changes
- **tests passing** - Verifies all tests pass successfully
- **README updated** - Ensures documentation reflects changes (when applicable)
- **README Table of Contents updated** - Keeps navigation current (when applicable)
- **History.md and `version` in gemspec are untouched** - Prevents version management conflicts
- **backward compatible** - Confirms changes don't break existing functionality
- **feature works in `elasticsearch_dynamic`** - Optional compatibility verification

## Usage

This template automatically populates when creating a new pull request in the repository. Contributors should:

1. Replace "DESCRIPTION HERE" with a clear description of the changes
2. Check all applicable boxes using `[x]`
3. Submit the pull request

## Example

```markdown
Add support for nested query parameters

- [x] tests added
- [x] tests passing
- [ ] README updated (if needed)
- [ ] README Table of Contents updated (if needed)
- [x] History.md and `version` in gemspec are untouched
- [x] backward compatible
- [x] feature works in `elasticsearch_dynamic`
```

## Dependencies
None (standard GitHub Markdown template)