# gemfiles

This directory contains Appraisal gemfiles used for testing the gem against multiple versions of dependencies. Appraisal allows us to test compatibility across different dependency versions by generating separate Gemfile configurations.

## Purpose

The `gemfiles` directory enables multi-version testing to ensure the gem works correctly with various combinations of dependency versions. This is particularly important for maintaining backward compatibility and verifying behavior across different environments.

## Sub-components

Each file in this directory represents a specific dependency version combination:

- **Generated Gemfiles**: Appraisal-generated files (e.g., `rails_6.0.gemfile`, `rails_7.0.gemfile`) that lock dependencies to specific versions for testing
- **Lock files**: Corresponding `.lock` files that pin exact dependency versions used during test runs

## Usage

These gemfiles are typically used in CI/CD pipelines and local testing via:

```bash
bundle exec appraisal install  # Install dependencies for all gemfiles
bundle exec appraisal rspec    # Run tests against all configurations
```

Individual gemfiles can be tested directly:

```bash
BUNDLE_GEMFILE=gemfiles/rails_6.0.gemfile bundle exec rspec
```

> **Note**: Files in this directory are auto-generated from the `Appraisals` file in the project root. Modifications should be made to the `Appraisals` file, not directly to these gemfiles.