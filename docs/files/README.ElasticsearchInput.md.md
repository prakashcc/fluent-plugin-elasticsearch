# Elasticsearch Input Plugin Documentation

## Purpose
A Fluentd input plugin that reads data from Elasticsearch clusters. Allows Fluentd to consume logs/data stored in Elasticsearch indices with configurable connection parameters, authentication, and timestamp parsing.

## Key Configuration Options

### Connection Settings
- **`host`** - Elasticsearch host (default: `localhost`)
- **`port`** - Elasticsearch port (default: `9200`)
- **`hosts`** - Multiple hosts for load balancing (format: `host1:port1,host2:port2`)
- **`scheme`** - Protocol scheme (e.g., `https`)
- **`path`** - URL path prefix

### Authentication & Security
- **`user`** / **`password`** - HTTP Basic authentication credentials (supports URL encoding with `%{}`)
- **`ssl_verify`** - SSL certificate verification (default: `true`)
- **`ca_file`** - CA certificate path
- **`client_cert`** / **`client_key`** / **`client_key_pass`** - Client certificate authentication
- **`ssl_version`** - SSL/TLS version (e.g., `TLSv1_2`)

### Timestamp Handling
- **`parse_timestamp`** - Parse `@timestamp` field (default: `false`)
- **`timestamp_key_format`** - Timestamp format (e.g., `%Y-%m-%dT%H:%M:%S.%N%z`)
- **`timestamp_key`** - Custom timestamp field name
- **`timestamp_parse_error_tag`** - Tag for timestamp parsing errors (default: `elasticsearch_plugin.input.time.error`)

### Performance Tuning
- **`http_backend`** - HTTP backend library (`excon` or `typhoeus`)
- **`request_timeout`** - HTTP request timeout (default: `5s`)
- **`reload_connections`** - Auto-reload host list (default: `true`)
- **`reload_on_failure`** - Reload nodes on failure (default: `false`)
- **`resurrect_after`** - Dead connection resurrection interval (default: `60s`)

### Additional Options
- **`custom_headers`** - Custom HTTP headers
- **`docinfo_fields`** / **`docinfo_target`** / **`docinfo`** - Document metadata handling
- **`with_transporter_log`** - Enable transport layer logging (default: `false`)
- **`sniffer_class_name`** - Custom sniffer class for node discovery

## Usage Example

```xml
<source>
  @type elasticsearch
  host localhost
  port 9200
  index_name fluentd
  type_name fluentd
  tag my.logs
</source>
```

### With Authentication & Multiple Hosts
```xml
<source>
  @type elasticsearch
  hosts host1:9200,host2:9200,host3:9200
  user demo
  password secret
  scheme https
  ssl_verify true
  parse_timestamp true
  timestamp_key_format %Y-%m-%dT%H:%M:%S.%N%z
  tag elasticsearch.logs
</source>
```

## Dependencies
- **elasticsearch-ruby** - Elasticsearch Ruby client library
- **elasticsearch-transport** - Transport layer for Elasticsearch connections
- Optional: **typhoeus** gem for improved HTTP keepalive support
- Optional: **strptime** gem for faster timestamp parsing (Ruby 2.0+)