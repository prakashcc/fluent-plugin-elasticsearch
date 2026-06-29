# Fluent::Plugin::Elasticsearch Documentation

## Purpose

A Fluentd plugin that sends logs to Elasticsearch for indexing and searching. Enables integration with Kibana for log visualization and analysis.

## Key Components

### Output Plugins
- **elasticsearch** - Main output plugin for sending logs to Elasticsearch
- **elasticsearch_data_stream** - Output plugin for Elasticsearch data streams

### Input Plugins
- **elasticsearch** - Input plugin for reading from Elasticsearch

### Filter Plugins
- **elasticsearch_genid** - Filter plugin for generating document IDs

## Requirements

| Plugin Version | Fluentd Version | Ruby Version |
|----------------|-----------------|--------------|
| >= 4.0.1 | >= v0.14.22 | >= 2.3 |
| >= 3.2.4 && < 4.0.1 | >= v0.14.22 | >= 2.1 |
| >= 2.0.0 && < 3.2.3 | >= v0.14.20 | >= 2.1 |
| < 2.0.0 | >= v0.12.0 | >= 1.9 |

**Note**: Requires faraday 2.0+ for versions >= 5.3.0

## Installation

```sh
gem install fluent-plugin-elasticsearch
```

## Basic Usage Example

```xml
<match my.logs>
  @type elasticsearch
  host localhost
  port 9200
  index_name fluentd
  type_name fluentd
</match>
```

### With Authentication

```xml
<match my.logs>
  @type elasticsearch
  host elasticsearch.example.com
  port 9200
  user elastic
  password secret
  scheme https
  ssl_verify true
</match>
```

### Logstash Format

```xml
<match my.logs>
  @type elasticsearch
  logstash_format true
  logstash_prefix myapp
</match>
```

### Cloud Deployment

```xml
<match my.logs>
  @type elasticsearch
  cloud_id your-cloud-id
  cloud_auth user:password
</match>
```

## Key Configuration Options

- **host/port** - Elasticsearch connection details
- **cloud_id/cloud_auth** - Elastic Cloud connection
- **user/password** - Authentication credentials
- **logstash_format** - Use Logstash-style index naming
- **index_name** - Target index name
- **enable_ilm** - Enable Index Lifecycle Management
- **ssl_verify** - Verify SSL certificates
- **template_name/template_file** - Index template configuration
- **pipeline** - Ingest pipeline name
- **bulk_message_request_threshold** - Bulk request size limit

## Dependencies

- fluentd (>= v0.14.22 for modern versions)
- elasticsearch gem (version must match Elasticsearch server version)
- elasticsearch-xpack gem (for ILM features, >= 7.4.0)
- faraday (>= 2.0 for versions >= 5.3.0)

## Maintainers

- Hiroshi Hatake (@cosmo0920)
- Kentaro Hayashi (@kenhys)

## Additional Resources

- Amazon Elasticsearch: Use [fluent-plugin-aws-elasticsearch-service](https://github.com/atomita/fluent-plugin-aws-elasticsearch-service)
- Full configuration details available in the complete README