# Bug Report Template Documentation

## Purpose
GitHub issue template for reporting bugs in the fluent-plugin-elasticsearch project. Guides users to provide structured, actionable bug reports and directs Kubernetes-specific questions to appropriate channels.

## Structure

### Metadata
- **Name**: Bug Report
- **About**: Helps users report bugs with proper context and directs K8s questions to discuss.kubernetes.io

### Sections

#### Pre-submission Checklist
- Link to contribution guidelines
- Optional confirmation of upstream reporting (for K8s/Helm users)

#### Problem
Free-form description of the issue

#### Steps to Replicate
Two options:
1. Clone/modify provided Gist template
2. Provide custom config and message example

#### Expected Behavior
Description of expected vs actual results

#### Environment Details
Required version information:
- **OS version**
- **Deployment type**: Bare metal, Docker, Kubernetes, etc.
- **Fluentd version**: v0.12, v0.14, or v1.0 (with command output)
- **ES plugin version**: 1.x, 2.x, or 3.x (with gem list)
- **Elasticsearch version** (optional)
- **ES templates** (optional)

## Usage
Users select this template when creating a new issue in the GitHub repository. It auto-populates with the structured format to ensure complete bug reports.

## Dependencies
- GitHub issue template system
- Referenced Gist: https://gist.github.com/pitr/9a518e840db58f435911
- External link: https://discuss.kubernetes.io/