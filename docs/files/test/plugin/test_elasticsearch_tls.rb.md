# test_elasticsearch_tls.rb

## Purpose
Unit test file for the Elasticsearch TLS plugin module (`Fluent::Plugin::ElasticsearchTLS`). Tests TLS/SSL version configuration handling, including minimum and maximum version settings, across different OpenSSL environments.

## Test Structure

### Test Classes
- **`TestElasticsearchTLS`** - Main test class containing all TLS configuration tests
- **`TestTLSModuleOutput`** - Mock Fluent output plugin that includes the ElasticsearchTLS module for testing

### Test Setup
- Detects OpenSSL TLS version support (`TLSv1`, `TLSv1_1`, `TLSv1_2`, `TLSv1_3`)
- Sets flags for `@use_tls_minmax_version` and `@enabled_tlsv1_3` based on environment

### Test Cases

#### Basic Configuration
- **`configure`** - Verifies default SSL version and nil max/min versions
- **`check USE_TLS_MINMAX_VERSION value`** - Validates constant matches environment capability

#### `set_tls_minmax_version_config` Sub-tests
- **`default`** - Tests default TLS configuration returns appropriate version options:
  - With TLSv1.3: `{max_version: TLS1_3, min_version: TLS1_2}`
  - Without TLSv1.3: `{max_version: nil, min_version: TLS1_2}`
  - Legacy environments: `{version: DEFAULT_VERSION}`

- **`errorous cases`** - Tests error handling:
  - Modern OpenSSL: Raises `Fluent::ConfigError` when only max or min version specified
  - Legacy OpenSSL: Logs warnings that version settings have no effect

## Dependencies
```ruby
require 'fluent/test/driver/output'
require 'fluent/plugin/output'
require 'fluent/plugin/elasticsearch_tls'
require '../helper'
```

## Usage Example
```ruby
# Run tests
ruby test/plugin/test_elasticsearch_tls.rb

# Test driver creation
driver = Fluent::Test::Driver::Output.new(TestTLSModuleOutput).configure('')
ssl_options = driver.instance.set_tls_minmax_version_config(:TLSv1_2, nil, nil)
```