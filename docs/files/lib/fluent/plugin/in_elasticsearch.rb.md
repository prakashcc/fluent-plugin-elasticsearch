# ElasticsearchInput Plugin Documentation

## Purpose
Fluentd input plugin that reads data from Elasticsearch using scroll API queries. Allows periodic polling of Elasticsearch indices and routing results to Fluentd's processing pipeline.

## Class

### `Fluent::Plugin::ElasticsearchInput < Input`
Main input plugin class for retrieving documents from Elasticsearch.

**Key Features:**
- Scroll API support for large result sets
- Slice-based parallel querying
- Configurable polling intervals
- SSL/TLS connection support
- Document metadata handling

## Configuration Parameters

### Connection
- `host` - Elasticsearch host (default: 'localhost')
- `port` - Port number (default: 9200)
- `scheme` - Protocol [:http, :https] (default: :http)
- `hosts` - Comma-separated host list
- `user` / `password` - Authentication credentials
- `path` - URL path prefix

### Query
- `tag` - **Required** - Output tag for events
- `index_name` - Index to query (default: "fluentd")
- `query` - Query hash (default: `{"sort" => ["_doc"]}`)
- `scroll` - Scroll context timeout (default: "1m")
- `size` - Documents per batch (default: 1000)
- `num_slices` - Parallel slice count (default: 1)

### Behavior
- `interval` - Polling interval in seconds (default: 5)
- `repeat` - Continuous polling (default: true)
- `parse_timestamp` - Parse timestamp field (default: false)
- `timestamp_key_format` - Timestamp format string

### SSL/TLS
- `ssl_verify` - Verify SSL certificates (default: true)
- `ssl_version` - SSL/TLS version (default: :TLSv1_2)
- `client_key` / `client_cert` - Client certificate paths
- `ca_file` - CA certificate path

### Advanced
- `http_backend` - HTTP client [:excon, :typhoeus] (default: :excon)
- `request_timeout` - Request timeout (default: 5s)
- `reload_connections` - Reload connections (default: true)
- `docinfo` - Include document metadata (default: false)
- `docinfo_fields` - Metadata fields to extract

## Dependencies

```ruby
require 'elasticsearch'
require 'faraday/excon'
require 'fluent/log-ext'
require 'fluent/plugin/input'
```

Optional: `typhoeus` gem for alternative HTTP backend

## Usage Example

```xml
<source>
  @type elasticsearch
  tag es.data
  
  # Connection
  host localhost
  port 9200
  scheme http
  
  # Query
  index_name myindex-*
  query {
    "query": {
      "range": {
        "@timestamp": {
          "gte": "now-5m"
        }
      }
    },
    "sort": ["_doc"]
  }
  
  # Behavior
  interval 60
  repeat true
  size 500
  scroll 2m
  
  # SSL (if needed)
  scheme https
  ssl_verify true
  ca_file /path/to/ca.crt
</source>
```

## Key Methods

- `configure(conf)` - Validates and initializes configuration
- `backend_options` - Sets HTTP client-specific SSL options
- `get_escaped_userinfo(host_str)` - URL-encodes credentials in host strings
- `create_time_parser` - Creates timestamp parser if enabled

## Error Handling

**UnrecoverableRequestFailure** - Raised for fatal Elasticsearch request errors

## Notes

- Supports Elasticsearch scroll API for efficient large dataset retrieval
- Credentials in configuration can use `%{value}` syntax for URL encoding
- Uses helpers: `:timer`, `:thread` for polling implementation