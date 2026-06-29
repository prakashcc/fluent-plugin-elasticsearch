# Elasticsearch Simple Sniffer

## Purpose
A custom sniffer implementation for Elasticsearch transport that returns the configured transport hosts without performing actual host discovery. Provides a simplified alternative to Elasticsearch's default sniffer behavior.

## Classes

### `Fluent::Plugin::ElasticsearchSimpleSniffer`
Extends the Elasticsearch transport sniffer class to override host discovery behavior.

**Inherits:** `TRANSPORT_CLASS::Transport::Sniffer`

**Methods:**
- `hosts()` - Returns the list of hosts from the transport configuration without performing discovery; logs debug information if logger is available

## Dependencies
- `elasticsearch` - Elasticsearch Ruby client library
- `elasticsearch_compat` (relative) - Compatibility layer for Elasticsearch transport classes (provides `TRANSPORT_CLASS`)

## Usage Example

```ruby
require 'fluent/plugin/elasticsearch_simple_sniffer'

# Used within Fluent plugin configuration
transport = Elasticsearch::Client.new(
  hosts: ['localhost:9200'],
  sniffer_class: Fluent::Plugin::ElasticsearchSimpleSniffer
)

# The sniffer will return configured hosts instead of discovering nodes
sniffer = Fluent::Plugin::ElasticsearchSimpleSniffer.new(transport)
hosts = sniffer.hosts  # Returns ['localhost:9200']
```

## Notes
- Bypasses Elasticsearch's automatic node discovery
- Useful for static cluster configurations or restricted network environments
- Includes debug logging for troubleshooting host configuration