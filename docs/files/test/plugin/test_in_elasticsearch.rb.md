# Elasticsearch Input Plugin Test Documentation

## Purpose
Test suite for the Fluent Elasticsearch input plugin (`in_elasticsearch.rb`). Validates the plugin's ability to query and retrieve data from Elasticsearch, including search operations, scroll API usage, and configuration handling.

## Test Class

### `ElasticsearchInputTest`
Main test class that extends `Test::Unit::TestCase` with FlexMock and Fluent test helpers.

**Mixins:**
- `FlexMock::TestCase` - For mock object support
- `Fluent::Test::Helpers` - Fluent testing utilities

## Key Methods

### Setup & Configuration

#### `setup()`
Initializes test environment, clears logs, and determines HTTP method based on Elasticsearch version (POST for 7.9.0+, GET for earlier versions).

#### `driver(conf='')`
Creates and configures a Fluent input driver instance for testing.

**Parameters:**
- `conf` - Configuration string (default: empty)

**Returns:** Fluent::Test::Driver::Input instance

#### `elasticsearch_version()`
Determines Elasticsearch version for compatibility testing.

**Returns:** Version string (e.g., "7.9.0")

### Test Helpers

#### `stub_elastic_info(url, version)`
Stubs Elasticsearch info endpoint for testing.

**Parameters:**
- `url` - Elasticsearch URL (default: "http://localhost:9200/")
- `version` - ES version to simulate

#### `sample_response(index_name="fluentd")`
Generates mock Elasticsearch search response.

**Returns:** JSON string with sample hit data

#### `sample_scroll_response()`
Generates mock scroll API response with scroll_id and hit data.

**Returns:** JSON string with scrollable results

#### `sample_scroll_response_2()`
Generates second page of scroll results.

**Returns:** JSON string with additional hit data

#### `sample_scroll_response_terminate()`
Generates final scroll response with no results and `terminated_early` flag.

**Returns:** JSON string indicating scroll completion

## Configuration

### Default CONFIG
```ruby
tag raw.elasticsearch
interval 2
```

## Dependencies

- `fluent/test/helpers` - Fluent testing framework
- `fluent/test/driver/input` - Input plugin driver
- `fluent/plugin/in_elasticsearch` - Plugin under test
- `flexmock/test_unit` - Mocking framework
- `json` - JSON parsing
- `date` - Date handling

## Usage Example

```ruby
def test_basic_query
  stub_elastic_info
  d = driver(CONFIG)
  
  # Run driver and verify events
  d.run(expect_emits: 1) do
    # Test logic here
  end
end
```

## Notes
- Handles Elasticsearch version compatibility (7.9.0+ uses POST, earlier uses GET)
- Provides mock responses for search and scroll APIs
- Includes sample data with timestamps and metadata