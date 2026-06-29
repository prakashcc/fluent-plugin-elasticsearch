# Elasticsearch Output Plugin Documentation

## Purpose
Fluent output plugin for sending logs to Elasticsearch. Handles bulk indexing, connection management, index templates, ILM (Index Lifecycle Management), and various Elasticsearch-specific features.

## Main Class
**`Fluent::Plugin::ElasticsearchOutput`** - Main output plugin class inheriting from `Fluent::Plugin::Output`

## Key Features
- Bulk write operations to Elasticsearch
- Logstash-compatible index formatting
- Connection pooling and retry logic
- Index template management
- Index Lifecycle Management (ILM) support
- SSL/TLS support
- Compression support
- Cloud deployment support (Elastic Cloud)

## Custom Exceptions
- `RecoverableRequestFailure` - Retryable errors
- `UnrecoverableRequestFailure` - Fatal errors
- `RetryStreamEmitFailure` - Stream emission failures
- `MissingIdFieldError` - Missing document ID field
- `RetryStreamError` - Contains retry stream for partial failures

## Configuration Parameters

### Connection
- `host` - Elasticsearch host (default: 'localhost')
- `port` - Port number (default: 9200)
- `scheme` - Protocol :http or :https (default: :http)
- `hosts` - Multiple hosts configuration
- `cloud_id` - Elastic Cloud deployment ID
- `user`/`password` - Authentication credentials
- `cloud_auth` - Cloud authentication

### Index Configuration
- `index_name` - Target index (default: "fluentd")
- `logstash_format` - Use Logstash naming (default: false)
- `logstash_prefix` - Index prefix (default: "logstash")
- `logstash_dateformat` - Date format (default: "%Y.%m.%d")
- `type_name` - Document type (default: "fluentd")
- `target_index_key` - Dynamic index from record field

### Operations
- `write_operation` - Operation type (default: "index")
- `id_key` - Field for document ID
- `routing_key` - Routing key field
- `parent_key` - Parent document field

### Performance
- `request_timeout` - Request timeout (default: 5s)
- `reload_connections` - Reload connections (default: true)
- `resurrect_after` - Retry interval (default: 60s)

### Security
- `ssl_verify` - Verify SSL certificates (default: true)
- `client_key` - Client certificate key

## Constants
- `DEFAULT_BUFFER_TYPE` - "memory"
- `DEFAULT_ELASTICSEARCH_VERSION` - 5
- `DEFAULT_TYPE_NAME_ES_7x` - "_doc"
- `DEFAULT_TYPE_NAME` - "fluentd"
- `DEFAULT_POLICY_ID` - "logstash-policy"
- `ES9_CONTENT_TYPE` - Content type for ES 9.x

## Dependencies
```ruby
elasticsearch        # Elasticsearch client
excon               # HTTP client
faraday/excon       # Faraday adapter
fluent/plugin/output # Base output plugin
oj_serializer       # Fast JSON serialization (optional)
strptime            # Fast time parsing (optional)
```

## Usage Example
```ruby
<match **>
  @type elasticsearch
  host localhost
  port 9200
  index_name myapp
  logstash_format true
  logstash_prefix myapp
  <buffer>
    @type memory
    flush_interval 10s
  </buffer>
</match>
```

## Related Modules
- `elasticsearch_compat` - Version compatibility
- `elasticsearch_error_handler` - Error handling
- `elasticsearch_index_template` - Template management
- `elasticsearch_index_lifecycle_management` - ILM support
- `elasticsearch_tls` - TLS/SSL configuration