# test_out_elasticsearch_dynamic.rb

## Purpose
Test suite for the `ElasticsearchOutputDynamic` Fluentd plugin, which validates dynamic Elasticsearch output functionality including configuration, version detection, request stubbing, and record handling.

## Main Class
- **`ElasticsearchOutputDynamic`** - Test class inheriting from `Test::Unit::TestCase`

## Key Methods/Helpers

### Setup & Configuration
- **`setup`** - Initializes test environment and driver
- **`driver(conf, es_version)`** - Creates and configures test driver with specified Elasticsearch version
- **`test_configure`** - Tests plugin configuration with host, port, scheme, authentication, and path settings

### Version Detection
- **`elasticsearch_version`** - Returns current Elasticsearch version based on transport class
- **`elasticsearch_transport_layer_decoupling?`** - Checks if version >= 7.14.0
- **`elastic_transport_layer?`** - Checks if version >= 8.0.0
- **`elasticsearch_miscellaneous_content_type?`** - Checks if version >= 9.0.0

### Test Data
- **`sample_record`** - Returns flat sample record with age, request_id, parent_id, routing_id
- **`nested_sample_record`** - Returns nested sample record structure
- **`default_type_name`** - Returns default Elasticsearch type name

### Request Stubbing
- **`stub_elastic(url)`** - Stubs successful bulk POST requests, captures index commands
- **`stub_elastic_info(url, version)`** - Stubs Elasticsearch info endpoint
- **`stub_elastic_unavailable(url)`** - Stubs 503 Service Unavailable response
- **`stub_elastic_timeout(url)`** - Stubs timeout behavior
- **`stub_elastic_with_store_index_command_counts(url)`** - Tracks command counts per URL

### Assertions
- **`assert_logs_include(logs, msg, exp_matches)`** - Verifies log message occurrences

## Dependencies
```ruby
require 'fluent/test/helpers'
require 'fluent/test/driver/output'
require 'flexmock/test_unit'
require 'fluent/plugin/out_elasticsearch_dynamic'
```

## Usage Example
```ruby
# Configure driver with custom settings
config = %{
  host logs.google.com
  port 777
  scheme https
  user john
  password doe
}
instance = driver(config).instance

# Stub Elasticsearch requests
stub_elastic_info()
stub_elastic()
```