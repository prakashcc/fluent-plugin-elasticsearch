# gemfiles

## Purpose

The `gemfiles` folder contains alternative Gemfile configurations used for testing the project against different versions of dependencies, specifically different Elasticsearch versions. These gemfiles enable the project to maintain compatibility across multiple versions of key dependencies by allowing the test suite to run against each supported version independently. For example, `Gemfile.elasticsearch.v6` would specify Elasticsearch version 6.x dependencies, allowing developers to verify that the codebase works correctly with that specific version. This approach, commonly used with tools like Appraisal, ensures backward compatibility and helps identify version-specific issues before they reach production.