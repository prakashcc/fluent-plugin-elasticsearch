# OjSerializerTest Documentation

## Purpose
Unit test file for the Oj serializer plugin in Fluent, verifying JSON serialization/deserialization functionality using the Oj gem.

## Test Classes

### `OjSerializerTest`
Tests the Oj serializer implementation for Fluent plugin.

**Methods:**
- `setup` - Initializes the Oj serializer instance, skips tests if Oj gem is unavailable
- `test_serializer` - Verifies serialization (dump) and deserialization (load) operations

## Dependencies
- `test/helper` - Test utilities
- `elasticsearch` - Elasticsearch client library
- `fluent/plugin/oj_serializer` - The serializer being tested (conditionally loaded)
- `oj` gem (optional) - Required for tests to run

## Usage Example

```ruby
# Run this specific test
ruby test/plugin/test_oj_serializer.rb

# The test verifies:
data = {"message" => "Hi"}
serializer.dump(data)  # => '{"message":"Hi"}'
serializer.load('{"message":"Hi"}')  # => {"message"=>"Hi"}
```

## Notes
- Tests are skipped gracefully if the Oj gem is not installed
- Validates bidirectional conversion between Ruby hashes and JSON strings
- Uses Test::Unit framework for assertions