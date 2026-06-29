# test_log-ext.rb

## Purpose
Test suite for Fluentd's log extension functionality (`fluent/log-ext`). Verifies that log level predicate methods (e.g., `debug?`, `info?`) are properly available on `Fluent::Log` instances.

## Test Classes

### `TestFluentLogExtHandler`
Tests the availability of log level checking methods on `Fluent::Log` objects.

**Setup:**
- Creates a dummy log device for testing
- Initializes a `ServerEngine::DaemonLogger` with INFO level
- Wraps it in a `Fluent::Log` instance

**Test Methods:**
- `test_trace?` - Verifies `trace?` method is NOT available
- `test_debug?` - Verifies `debug?` method is available
- `test_info?` - Verifies `info?` method is available
- `test_warn?` - Verifies `warn?` method is available
- `test_error?` - Verifies `error?` method is available
- `test_fatal?` - Verifies `fatal?` method is available

## Dependencies
- `helper` - Test helper utilities
- `fluent/log-ext` - Fluentd log extensions (module under test)
- `Test::Unit::TestCase` - Ruby testing framework
- `Fluent::Test::DummyLogDevice` - Mock log device
- `ServerEngine::DaemonLogger` - Underlying logger implementation
- `Fluent::Log` - Fluentd log wrapper

## Usage Example
```ruby
# Run tests
ruby test/test_log-ext.rb
```

## Notes
- The file content appears duplicated in the source
- Tests verify method presence using `respond_to?` rather than testing actual logging behavior
- `trace?` is explicitly tested as unavailable (not part of standard log levels)