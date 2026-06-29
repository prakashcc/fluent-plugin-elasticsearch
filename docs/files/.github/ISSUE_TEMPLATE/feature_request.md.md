# Feature Request Template Documentation

## Purpose
GitHub issue template for submitting feature requests to the fluent-plugin-elasticsearch project. Provides a structured format to help contributors describe proposed features clearly and completely.

## Structure

### Front Matter
- **name**: "Feature request"
- **about**: "Suggest an idea for this project"

### Template Sections

1. **Contribution Guideline Checkbox**
   - Ensures users have read the project's contribution guidelines

2. **Problem Description**
   - Prompts users to explain the problem or need driving the feature request

3. **Proposed Solution**
   - Space to describe the desired implementation or behavior

4. **Alternatives Considered**
   - Section for documenting other approaches or solutions evaluated

5. **Additional Context**
   - Optional area for supplementary information, examples, or screenshots

## Usage

This template is automatically loaded when users create a new issue and select "Feature request" from the issue type options in the GitHub repository.

### Example Flow
```markdown
- [x] read the contribution guideline

**Is your feature request related to a problem?**
I'm frustrated when bulk indexing fails without detailed error information.

**Describe the solution you'd like**
Add verbose error logging option for bulk operations.

**Describe alternatives you've considered**
- Manual log parsing
- External monitoring tools

**Additional context**
Screenshot of current error output attached.
```

## Dependencies
- GitHub Issues system
- Repository's CONTRIBUTING.md file (referenced in checkbox)