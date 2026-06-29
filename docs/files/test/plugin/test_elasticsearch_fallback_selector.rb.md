# test_elasticsearch_fallback_selector.rb

## Purpose
Tests the Elasticsearch fallback selector functionality for the Fluentd Elasticsearch output plugin. Verifies that the plugin correctly falls back to available Elasticsearch hosts when primary hosts are unavailable or return errors.

## Test Class

### `ElasticsearchFallbackSelectorTest`
Tests the fallback behavior when Elasticsearch hosts fail during connection/info retrieval.

**Key Methods:**
- `setup` - Initializes test environment and clears logs
- `stub_elastic(url)` - Stubs HTTP POST requests to Elasticsearch bulk API
- `stub_elastic_info(url, version)` - Stubs successful Elasticsearch info endpoint
- `stub_elastic_info_not_found(url)` - Stubs 404 response from info endpoint
- `stub_elastic_info_unavailable(url)` - Stubs 503 response from info endpoint
- `elasticsearch_version` - Returns appropriate ES version based on transport class
- `sample_record(content)` - Generates test record with default fields
- `driver(conf)` - Creates and configures Fluentd test driver

**Tests:**
- `test_fallback_on_info` - Verifies fallback to available host when first hosts fail (404, 503)

## Dependencies
- `fluent/test/driver/output` - Fluentd test framework
- `fluent/plugin/out_elasticsearch` - Elasticsearch output plugin
- `test/helper` - Test helper utilities
- `webmock` (implicit) - For HTTP request stubbing
- `test-unit` - Testing framework

## Usage Example

```ruby
# Run the test
ruby test/plugin/test_elasticsearch_fallback_selector.rb

# Test configuration used
config = %[
  hosts localhost:9202,localhost:9201,localhost:9200
  selector_class_name Fluent::Plugin::ElasticseatchFallbackSelector
  @log_level debug
  with_transporter_log true
  reload_connections true
  reload_after 10
  catch_transport_exception_on_retry false
]
```

## Notes
- File contains duplicate code blocks (likely a copy-paste error)
- Includes TODO comment for additional "feed phase test case"
- Tests exception handling with `catch_transport_exception_on_retry false`