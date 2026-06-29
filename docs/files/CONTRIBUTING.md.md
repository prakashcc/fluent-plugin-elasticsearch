# CONTRIBUTING.md Documentation

## Purpose
Provides guidelines and instructions for contributors to the `fluent-plugin-elasticsearch` project, outlining how to ask questions, report bugs, and submit patches.

## Content Structure

### Sections

1. **Questions & Problems**
   - Directs users to official documentation resources
   - Encourages opening GitHub issues for further questions

2. **Bug Reports**
   - Instructions for reporting bugs or documentation errors
   - Emphasizes using issue/PR templates

3. **Patch Guidelines**
   - Best practices for submitting patches:
     - Write tests
     - Run tests using `bundle exec rake test`
     - Follow commit message conventions

## Key Information

### Resources Referenced
- Official Fluentd documentation: https://docs.fluentd.org/output/elasticsearch
- Plugin README: https://github.com/uken/fluent-plugin-elasticsearch/blob/master/README.md
- Issue tracker: https://github.com/uken/fluent-plugin-elasticsearch/issues

### Testing Command
```bash
bundle exec rake test
```

### External Dependencies
- Link to commit message guidelines: https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

## Note
This is a contributing guide document (not code), containing no exports, functions, or classes. It serves as procedural documentation for project contributors.