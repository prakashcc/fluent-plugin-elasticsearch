# Gemfile.elasticsearch.v6

## Purpose
Bundler configuration file for testing fluent-plugin-elasticsearch with Elasticsearch version 6.x dependencies.

## Configuration

### Dependencies
- **Parent gemspec**: References `fluent-plugin-elasticsearch.gemspec` from parent directory
- **elasticsearch** (~> 6.8.1): Elasticsearch client library v6
- **elasticsearch-xpack**: Elasticsearch X-Pack extensions
- **oj**: Optimized JSON parser

### Development/Testing Dependencies
- **simplecov**: Code coverage analysis (not auto-required)
- **coveralls** (>= 0.8.0): Coverage reporting service integration (not auto-required)
- **strptime**: Fast time parsing (Ruby 2.x only, MRI only)
- **irb**: Interactive Ruby shell (Ruby >= 2.6, MRI only)

## Usage
```bash
# Use this Gemfile for testing with Elasticsearch 6.x
bundle install --gemfile=gemfiles/Gemfile.elasticsearch.v6

# Run tests with this environment
BUNDLE_GEMFILE=gemfiles/Gemfile.elasticsearch.v6 bundle exec rake test
```

## Notes
- Part of a multi-version testing strategy for Elasticsearch compatibility
- Conditionally loads gems based on Ruby engine (MRI) and version
- Coverage tools configured for CI/CD integration