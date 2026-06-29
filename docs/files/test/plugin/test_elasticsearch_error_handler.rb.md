# test_elasticsearch_error_handler.rb

## Purpose
Unit tests for the Elasticsearch error handler plugin in Fluentd. Tests error handling logic for Elasticsearch bulk operation responses, particularly focusing on 400-level errors and error recovery mechanisms.

## Test Classes

### `TestElasticsearchErrorHandler`
Main test class for error handler functionality.

### `TestPlugin`
Mock plugin class simulating Elasticsearch output plugin behavior.

**Attributes:**
- `log` - Logger instance
- `error_events` - Array of emitted error events
- `unrecoverable_error_types` - Array of unrecoverable error type strings
- `log_es_400_reason` - Boolean flag for logging 400 error reasons
- `write_operation` - Operation type (default: 'index')

**Methods:**
- `router()` - Returns self
- `emit_error_event(tag, time, record, e)` - Stores error events
- `process_message(...)` - Returns meta, header, record tuple
- `get_affinity_target_indices(chunk)` - Returns empty hash
- `append_record_to_messages(...)` - Raises exception if record contains 'raise' flag

### `MockChunk`
Simulates chunk data for testing.

**Methods:**
- `msgpack_each` - Yields time and record from test records

### `MockMsgpackChunk`
Simulates MessagePack-encoded chunk data.

**Methods:**
- `msgpack_each` - Unpacks and yields time and record pairs

### `MockUnpackedMsg`
Simulates unpacked message data.

**Methods:**
- `each` - Yields time/record hashes

### `TEST400ResponseReason`
Nested test class for testing 400 response error logging with debug level enabled.

## Usage Example

```ruby
# Setup
@plugin = TestPlugin.new(@log)
@handler = Fluent::Plugin::ElasticsearchErrorHandler.new(@plugin)

# Test 400 error response handling
records = [{time: 123, record: {"foo" => "bar", '_id' => 'abc'}}]
response = parse_response(elasticsearch_error_response_json)
chunk = MockChunk.new(records)
@handler.handle_error(response, 'tag', chunk, records)
```

## Dependencies
- `fluent/plugin/out_elasticsearch`
- `fluent/plugin/elasticsearch_error_handler`
- `json`
- `msgpack`
- `test/helper`
- `Test::Unit::TestCase`