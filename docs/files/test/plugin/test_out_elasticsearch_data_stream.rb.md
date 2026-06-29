# test_out_elasticsearch_data_stream.rb

## Purpose
Test suite for the Elasticsearch Data Stream output plugin for Fluentd. Verifies functionality for writing logs to Elasticsearch data streams, including ILM policy management, index template creation, and data stream operations.

## Key Classes

### `ElasticsearchOutputDataStreamTest`
Main test class that validates the Elasticsearch Data Stream output plugin.

**Includes:**
- `FlexMock::TestCase` - for mocking
- `Fluent::Test::Helpers` - for Fluentd test utilities

**Key Attributes:**
- `bulk_records` - stores bulk operation records for verification

**Key Constants:**
- `REQUIRED_ELASTIC_MESSAGE` - Minimum Elasticsearch version message
- `ELASTIC_DATA_STREAM_TYPE` - Plugin type identifier
- `RESPONSE_ACKNOWLEDGED` - Mock successful response
- `SAMPLE_RECORD_TIMESTAMP` - Timestamp for test records

## Main Methods

### Setup & Configuration
- `setup()` - Initializes test environment
- `driver(conf, es_version, client_version)` - Creates configured test driver
- `elasticsearch_version()` - Returns Elasticsearch version for testing
- `elasticsearch_transport_layer_decoupling?()` - Checks if transport >= 7.14.0
- `elastic_transport_layer?()` - Checks if transport >= 8.0.0

### Sample Data
- `sample_record()` - Returns record with timestamp
- `sample_record_no_timestamp()` - Returns record without timestamp
- `sample_record_with_hash()` - Returns record with hash field
- `sample_data_stream()` - Returns sample data stream configuration

### Stub Methods (for HTTP mocking)
- `stub_ilm_policy(name, url)` - Stubs ILM policy creation
- `stub_index_template(name, url)` - Stubs index template creation
- `stub_data_stream(name, url)` - Stubs data stream creation
- `stub_existent_data_stream?(name, url)` - Stubs data stream existence check
- `stub_existent_ilm?(name, url)` - Stubs ILM policy existence check
- `stub_existent_template?(name, url)` - Stubs template existence check (incomplete)

## Dependencies
- `test/helper` - Test helper utilities
- `date` - Date/time handling
- `fluent/test/helpers` - Fluentd test helpers
- `fluent/test/driver/output` - Output plugin test driver
- `flexmock/test_unit` - Mocking framework
- `fluent/plugin/out_elasticsearch_data_stream` - Plugin under test

## Usage Example
```ruby
# Create test driver with configuration
driver = driver('data_stream_name foo', 7, '7.14.0')

# Stub Elasticsearch endpoints
stub_ilm_policy("foo_ilm_policy")
stub_index_template("foo_tpl")
stub_data_stream("foo")

# Run test
driver.run(default_tag: 'test') do
  driver.feed(sample_record)
end
```