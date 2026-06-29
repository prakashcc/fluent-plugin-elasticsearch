# ElasticseatchFallbackSelector

## Purpose
Provides a simple fallback connection selector for Elasticsearch plugins. Always returns the first available connection from the connection pool.

## Classes

### `Fluent::Plugin::ElasticseatchFallbackSelector`
A basic selector implementation that includes `SELECTOR_CLASS::Base` functionality.

**Methods:**
- `select(options={})` - Returns the first connection from the available connections pool

## Usage Example

```ruby
selector = Fluent::Plugin::ElasticseatchFallbackSelector.new
connection = selector.select
# Always returns connections.first
```

## Dependencies
- `elasticsearch_compat` - Provides `SELECTOR_CLASS` constant and base selector functionality

## Notes
- **Typo**: Class name has typo: "Elasticseat**c**h" instead of "Elasticsearch"
- No load balancing or health checking - always selects first connection
- Suitable for single-node setups or simple fallback scenarios