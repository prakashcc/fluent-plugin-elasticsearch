# lib/fluent/log-ext.rb

## Purpose
Extends Fluentd's `Log` class with predicate methods required for compatibility with elasticsearch-ruby v7.0.0+ (`Elasticsearch::Loggable` interface).

## Exports

### Extended Class: `Fluent::Log`

Adds log level checking methods:

| Method | Description |
|--------|-------------|
| `debug?` | Returns `true` if log level is DEBUG or lower |
| `info?` | Returns `true` if log level is INFO or lower |
| `warn?` | Returns `true` if log level is WARN or lower |
| `error?` | Returns `true` if log level is ERROR or lower |
| `fatal?` | Returns `true` if log level is FATAL or lower |

## Usage Example

```ruby
require 'fluent/log-ext'

logger = Fluent::Log.new(STDOUT, Fluent::Log::LEVEL_INFO)

# Check log levels
if logger.debug?
  logger.debug "Debug message"
end

logger.info "Info message" if logger.info?
logger.warn "Warning message" if logger.warn?
```

## Dependencies

- `fluent/log` - Base Fluentd logging functionality

## Notes

- `trace?` method is intentionally not implemented (not required by `Elasticsearch::Loggable`)
- All methods compare `@level` against corresponding `LEVEL_*` constants
- Lower numeric values indicate more verbose logging levels