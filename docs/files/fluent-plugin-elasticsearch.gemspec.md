# fluent-plugin-elasticsearch.gemspec

## Purpose
Gem specification file for the `fluent-plugin-elasticsearch` package, which provides an Elasticsearch output plugin for the Fluent event collector (Fluentd).

## Gem Details

### Metadata
- **Name**: fluent-plugin-elasticsearch
- **Version**: 6.0.0
- **Authors**: diogo, pitr, Hiroshi Hatake
- **License**: Apache-2.0
- **Homepage**: https://github.com/uken/fluent-plugin-elasticsearch
- **Ruby Version**: >= 2.3

### Runtime Dependencies
- `fluentd` (>= 0.14.22)
- `faraday` (>= 2.0.0)
- `faraday-excon` (>= 2.0.0)
- `excon` (>= 0)
- `elasticsearch`

### Development Dependencies
- `rake`
- `webrick` (~> 1.7.0)
- `webmock` (~> 3)
- `test-unit` (~> 3.3.0)
- `minitest` (~> 5.8)
- `flexmock` (~> 2.0)

## Usage

### Installation
```bash
gem install fluent-plugin-elasticsearch
```

### In Gemfile
```ruby
gem 'fluent-plugin-elasticsearch', '~> 6.0.0'
```

### Building the Gem
```bash
gem build fluent-plugin-elasticsearch.gemspec
```

## Additional Resources
- **Changelog**: https://github.com/uken/fluent-plugin-elasticsearch/blob/master/History.md