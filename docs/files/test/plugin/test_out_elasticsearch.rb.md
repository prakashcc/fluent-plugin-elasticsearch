# Elasticsearch Output Plugin Test Documentation

## Purpose
Test suite for the Fluent Elasticsearch output plugin (`fluent/plugin/out_elasticsearch`). Validates plugin functionality including bulk operations, error handling, version compatibility, and request formatting across different Elasticsearch versions.

## Dependencies
- `fluent/test/helpers` - Fluent test utilities
- `fluent/test/driver/output` - Output plugin test driver
- `fluent/plugin/out_elasticsearch` - Plugin under test
- `flexmock/test_unit` - Mocking framework
- `date`, `json` - Standard Ruby libraries

## Main Class

### `ElasticsearchOutputTest < Test::Unit::TestCase`
Primary test class for Elasticsearch output plugin functionality.

**Includes:**
- `FlexMock::TestCase` - Mocking capabilities
- `Fluent::Test::Helpers` - Fluent test helpers

**Attributes:**
- `index_cmds` - Stores parsed index commands from requests
- `index_command_counts` - Counts index commands per URL
- `index_cmds_all_requests` - Stores all request commands

## Key Methods

### Setup & Configuration
- `setup()` - Initializes test environment, clears logs
- `driver(conf, es_version, client_version)` - Creates configured test driver with version mocking
- `elasticsearch_version()` - Determines Elasticsearch version from transport class

### Version Detection
- `elasticsearch_transport_layer_decoupling?()` - Checks if transport >= 7.14.0
- `elastic_perform_request_refactored?()` - Checks if Elasticsearch >= 8.8.0
- `elastic_transport_layer?()` - Checks if transport >= 8.0.0
- `elasticsearch_miscellaneous_content_type?()` - Checks if Elasticsearch >= 9.0.0

### Test Utilities
- `sample_record(content={})` - Generates test record with age, IDs, routing
- `nested_sample_record()` - Generates nested test record structure
- `default_type_name()` - Returns default type name constant

### HTTP Stubs
- `stub_elastic_info(url, version)` - Stubs Elasticsearch info endpoint
- `stub_elastic(url)` - Stubs bulk endpoint, captures index commands
- `stub_elastic_all_requests(url)` - Captures all bulk requests
- `stub_elastic_unavailable(url)` - Returns 503 error
- `stub_elastic_timeout(url)` - Simulates timeout
- `stub_elastic_with_store_index_command_counts(url)` - Counts commands per URL
- `stub_elastic_bad_argument(url)` - Returns 400 error with parsing exception
- `make_response_body(req, error_el, error_status, error)` - Generates mock Elasticsearch bulk response

## Usage Example

```ruby
# Basic test setup
def test_basic_write
  stub_elastic_info
  stub_elastic
  
  driver.run(default_tag: 'test') do
    driver.feed(sample_record)
  end
  
  assert_equal 2, @index_cmds.length
  assert_equal 'index', @index_cmds[0].keys[0]
end

# Testing with specific ES version
def test_version_specific
  d = driver('', 7, '"7.17"')
  stub_elastic_info("http://localhost:9200/", "7.17")
  
  # Run tests...
end

# Error handling test
def test_bad_argument_error
  stub_elastic_info
  stub_elastic_bad_argument
  
  # Verify error handling...
end
```

## Notes
- Supports multiple Elasticsearch versions (7.x, 8.x, 9.x+)
- Uses WebMock for HTTP stubbing
- Tests bulk API request/response handling
- Validates content-type headers based on ES version