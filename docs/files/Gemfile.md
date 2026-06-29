# Gemfile Documentation

## Purpose
Defines Ruby gem dependencies for the `fluent-plugin-elasticsearch` project. Configures the gem source and specifies both core dependencies (via gemspec) and development/testing dependencies.

## Key Dependencies

### Core
- **gemspec**: Loads dependencies specified in `fluent-plugin-elasticsearch.gemspec`

### Development/Testing
- **simplecov**: Code coverage analysis tool (not auto-required)
- **strptime**: Fast time parsing library (conditional: Ruby engine + version 2.x)
- **irb**: Interactive Ruby shell (conditional: Ruby engine + version ≥ 2.6)
- **elasticsearch-xpack**: X-Pack features for Elasticsearch (conditional: `USE_XPACK` environment variable)
- **oj**: Optimized JSON parser/generator

## Conditional Dependencies

| Gem | Condition |
|-----|-----------|
| `strptime` | `RUBY_ENGINE == "ruby" && RUBY_VERSION =~ /^2/` |
| `irb` | `RUBY_ENGINE == "ruby" && RUBY_VERSION >= "2.6"` |
| `elasticsearch-xpack` | `ENV["USE_XPACK"]` is set |

## Usage Example

```bash
# Install all dependencies
bundle install

# Install with X-Pack support
USE_XPACK=true bundle install

# Update dependencies
bundle update
```

## Notes
- Gems marked `require: false` must be manually required in code
- Source: `https://rubygems.org`
- Engine-specific gems ensure compatibility across Ruby implementations