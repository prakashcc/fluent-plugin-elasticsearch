# elasticsearch_error.rb

## Purpose
Defines custom error classes for Elasticsearch plugin operations in Fluentd, specifically for handling retry exhaustion scenarios.

## Exports

### Classes

#### `Fluent::Plugin::ElasticsearchError::RetryableOperationExhaustedFailure`
- **Inherits from**: `Fluent::UnrecoverableError`
- **Purpose**: Raised when a retryable Elasticsearch operation has exhausted all retry attempts and cannot be recovered
- **Type**: Unrecoverable error (will stop plugin execution)

## Usage Examples

```ruby
# Raise when retries are exhausted
raise Fluent::Plugin::ElasticsearchError::RetryableOperationExhaustedFailure,
      "Failed to index after #{max_retries} attempts"

# Rescue in error handling
begin
  # Elasticsearch operation with retries
rescue Fluent::Plugin::ElasticsearchError::RetryableOperationExhaustedFailure => e
  log.error "Operation failed permanently: #{e.message}"
  # Handle unrecoverable failure
end
```

## Dependencies

- `fluent/error` - Provides base `Fluent::UnrecoverableError` class