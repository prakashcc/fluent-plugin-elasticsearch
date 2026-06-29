# ISSUE_TEMPLATE.md

## Purpose
Provides a standardized template for reporting issues in the fluent-plugin-elasticsearch GitHub repository. Guides users to include all necessary information for efficient bug triage and resolution.

## Structure

### Checklist
- Ensures contributors have read the contribution guidelines

### Sections

**Problem**
- Description of the issue or bug

**Steps to Replicate**
- Option 1: Clone and modify provided Gist template
- Option 2: Provide custom configuration and message examples

**Expected Behavior**
- What should happen or questions to ask

**Version Information**
- OS version
- Deployment environment (Bare Metal/Docker/Kubernetes)
- Fluentd version (v0.12/v0.14/v1.0)
- Plugin version (1.x/2.x/3.x)
- Optional: Elasticsearch version and templates

## Usage

When creating a new issue:
1. Copy this template
2. Check the contribution guideline checkbox
3. Fill in each section with relevant details
4. Include version output from commands like `fluentd --version`
5. Attach gem list output or Gemfile.lock contents

## Dependencies
None (Markdown template file)

## Related
- [Contribution Guidelines](https://github.com/uken/fluent-plugin-elasticsearch/blob/master/CONTRIBUTING.md)
- [Replication Template Gist](https://gist.github.com/pitr/9a518e840db58f435911)