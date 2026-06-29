# ElasticsearchErrorHandler

## Purpose
Handles error responses from Elasticsearch bulk operations, categorizing errors, managing retries, and routing error events appropriately in Fluent plugin context.

## Classes

### `Fluent::Plugin::ElasticsearchErrorHandler`

Main error handler for Elasticsearch operations.

**Custom Exceptions:**
- `ElasticsearchVersionMismatch` - Unrecognized response format
- `ElasticsearchSubmitMismatch` - Record count mismatch between submission and response
- `ElasticsearchRequestAbortError` - Unrecoverable error requiring abort
- `ElasticsearchError` - General Elasticsearch error

**Key Methods:**

#### `initialize(plugin)`
Creates handler with reference to parent Elasticsearch plugin.

#### `unrecoverable_error?(type)` → Boolean
Checks if error type is unrecoverable based on plugin configuration.

#### `unrecoverable_record_error?(type)` → Boolean
Checks if error is unrecoverable at record level (e.g., `json_parse_exception`).

#### `handle_error(response, tag, chunk, bulk_message_count, extracted_values, unpacked_msg_arr)`
Main error processing logic:
- Parses Elasticsearch bulk response
- Categorizes errors by status code and type
- Builds retry stream for recoverable errors
- Emits error events for unrecoverable records
- Collects statistics on success/failure types

**Status Code Handling:**
- `200/201` - Success
- `409` - Duplicate (on CREATE operations)
- `400` - Bad argument (emits error event)
- Other - Type-based retry or error routing

## Dependencies
- `fluent/event` - Event stream handling
- `fluent/error` - Fluent error classes
- `elasticsearch_constants` - Operation constants (INDEX_OP, CREATE_OP, UPSERT_OP, UPDATE_OP)

## Usage Example

```ruby
# Within Elasticsearch output plugin
handler = Fluent::Plugin::ElasticsearchErrorHandler.new(self)

begin
  handler.handle_error(
    es_response,
    tag,
    chunk,
    bulk_message_count,
    extracted_values,
    unpacked_messages
  )
rescue ElasticsearchErrorHandler::RetryStreamError => e
  # Retry failed records
  retry_stream = e.retry_stream
end
```

## Statistics Tracked
- `:successes` - Successful operations
- `:duplicates` - 409 conflicts on CREATE
- `:bad_argument` - 400 errors
- `:errors_nil_resp` - Nil response items
- `:errors_bad_resp` - Malformed responses
- `:errors_block_resp` - String error responses
- `[error_type]` - Counts per Elasticsearch error type