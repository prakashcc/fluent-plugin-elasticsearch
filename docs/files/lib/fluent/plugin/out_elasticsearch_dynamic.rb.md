# Elasticsearch Dynamic Output Plugin

## Purpose
A deprecated Fluentd output plugin that extends `ElasticsearchOutput` to support dynamic configuration parameters based on event data. Allows runtime evaluation of connection and indexing parameters per event.

## Exports

### Classes
- **`ElasticsearchOutputDynamic`** - Main plugin class extending `ElasticsearchOutput`
  - Registered as: `'elasticsearch_dynamic'`

### Configuration Parameters
- `delimiter` - String delimiter for parameter expansion (default: `"."`)

### Constants
- **`DYNAMIC_PARAM_NAMES`** - Array of configurable dynamic parameter names
- **`DYNAMIC_PARAM_SYMBOLS`** - Corresponding instance variable symbols
- **`RequestInfo`** - Struct for host and index information

### Methods
- **`configure(conf)`** - Initializes dynamic configuration evaluation
- **`create_meta_config_map()`** - Maps metadata keys for Elasticsearch operations
- **`client(host, compress_connection)`** - Creates/retrieves Elasticsearch client with dynamic connection options

## Dynamic Parameters
Supports runtime evaluation of:
- `hosts`, `host`, `port`
- `include_timestamp`, `logstash_format`, `logstash_prefix`, `logstash_dateformat`
- `time_key`, `utc_index`, `index_name`, `tag_key`, `type_name`
- `id_key`, `parent_key`, `routing_key`, `write_operation`

## Usage Example

```ruby
<match pattern.**>
  @type elasticsearch_dynamic
  host "#{record['target_host']}"
  index_name "logs-${tag}"
  delimiter "."
</match>
```

## Dependencies
- `fluent/plugin/out_elasticsearch` - Parent class
- `Fluent::Plugin` - Plugin registration
- `Elasticsearch::Client` - Elasticsearch client library

## Notes
⚠️ **DEPRECATED**: This plugin is deprecated and will be removed. Use the standard Elasticsearch plugin instead.