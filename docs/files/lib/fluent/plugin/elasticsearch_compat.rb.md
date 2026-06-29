# elasticsearch_compat.rb

## Purpose
Provides compatibility layer for different versions of Elasticsearch Ruby client libraries. Handles namespace differences between `elastic-transport` and `elasticsearch-transport` gems, and version-specific requirements.

## Exports

### Global Constants
- **`::TRANSPORT_CLASS`** - Set to either `Elastic::Transport` or `Elasticsearch::Transport` depending on which gem is available
- **`::SELECTOR_CLASS`** - Set to the appropriate selector class from either `Elastic::Transport` or `Elasticsearch::Transport` namespace
- **`::Elasticsearch::UnsupportedProductError`** - Custom exception class (defined if not already present)

## Dependencies

### Conditional Requirements
- `elastic/transport` - Preferred transport library (elastic-transport gem)
- `elasticsearch/transport` - Fallback transport library (elasticsearch gem)
- `elasticsearch/xpack` - For Elasticsearch < 8.0.0
- `elasticsearch/api` - For Elasticsearch >= 8.0.0
- `elastic/transport/transport/connections/selector` OR `elasticsearch/transport/transport/connections/selector`

## Usage Example

```ruby
require 'fluent/plugin/elasticsearch_compat'

# Use the dynamically assigned transport class
client = ::TRANSPORT_CLASS::Client.new(hosts: ['localhost:9200'])

# Use the selector class
selector = ::SELECTOR_CLASS::RoundRobin.new

# Handle unsupported product errors
begin
  # elasticsearch operations
rescue ::Elasticsearch::UnsupportedProductError => e
  # handle compatibility issue
end
```

## Notes
- Uses `LoadError` rescue blocks to gracefully handle missing gems
- Supports both old (`elasticsearch-transport`) and new (`elastic-transport`) gem naming conventions
- Ensures backward compatibility across Elasticsearch client versions 7.x and 8.x