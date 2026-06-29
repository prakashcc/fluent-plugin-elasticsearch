# Test: Elasticsearch Genid Filter Plugin

## Purpose
Unit tests for the Fluent Elasticsearch Genid Filter plugin, which generates unique hash IDs for log records. Tests cover random UUID generation and deterministic hashing based on record content.

## Test Classes

### `ElasticsearchGenidFilterTest`
Main test class for the genid filter functionality.

**Methods:**
- `setup` - Initializes Fluent test environment
- `create_driver(conf='')` - Creates test driver with optional configuration
- `sample_record` - Returns sample log record with test data
- `test_configure` - Verifies default configuration (`hash_id_key='_hash'`)
- `test_filter` - Tests UUID-based hash generation with custom keys

### `UseRecordAsSeedTest`
Nested test class for deterministic hash generation from record fields.

**Test Methods:**
- `test_simple` - Tests hashing with different algorithms (MD5, SHA1, SHA256, SHA512)
- `test_record_with_tag` - Tests including Fluentd tag in hash seed
- `test_record_with_time` - Tests including timestamp in hash seed

## Configuration Tests

**Invalid Configuration:**
- Raises `Fluent::ConfigError` when `use_record_as_seed true` without `record_keys`

**Valid Configurations:**
- Default: `hash_id_key="_hash"`
- Custom key: `hash_id_key="_edited"`
- With seed: `use_record_as_seed=true`, `record_keys=age,parent_id,routing_id,custom_key`

## Usage Examples

```ruby
# Basic UUID generation test
d = create_driver("hash_id_key _hash")
d.feed(time, {'age' => 26, 'request_id' => '42'})

# Deterministic hash with SHA256
d = create_driver(%[
  use_record_as_seed true
  record_keys age,parent_id,routing_id
  hash_type sha256
])
```

## Dependencies
- `fluent/test/helpers` - Fluent test utilities
- `fluent/test/driver/filter` - Filter driver for testing
- `fluent/plugin/filter_elasticsearch_genid` - Plugin under test
- `flexmock/test_unit` - Mocking framework
- `json`, `date`, `base64` - Standard libraries