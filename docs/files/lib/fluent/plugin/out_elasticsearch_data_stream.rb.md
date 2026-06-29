# Elasticsearch Data Stream Output Plugin

## Purpose
A Fluentd output plugin that writes logs to Elasticsearch data streams. Extends the base `ElasticsearchOutput` plugin to support Elasticsearch's data stream feature, which provides a streamlined way to manage time-series data with automatic index lifecycle management (ILM).

## Exports

### Classes
- **`ElasticsearchOutputDataStream`**: Main plugin class that handles data stream creation and management

## Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data_stream_name` | string | (required) | Name of the data stream |
| `data_stream_ilm_name` | string | `{data_stream_name}_policy` | ILM policy name |
| `data_stream_template_name` | string | `{data_stream_name}_template` | Index template name |
| `data_stream_ilm_policy` | string | default-ilm-policy.json | ILM policy definition |
| `data_stream_ilm_policy_overwrite` | bool | false | Whether to overwrite existing ILM policy |
| `data_stream_template_use_index_patterns_wildcard` | bool | true | Use wildcard in index patterns |
| `use_legacy_template` | bool | false | Use legacy template format (disabled by default) |

## Key Features

- **Data Stream Management**: Automatically creates and manages Elasticsearch data streams
- **ILM Policy Support**: Configurable index lifecycle management policies
- **Template Management**: Handles index template creation
- **Validation**: Validates data stream names against Elasticsearch naming conventions
- **Placeholder Support**: Supports dynamic data stream names with placeholders

## Validation Rules

Data stream names must follow these rules:
- No invalid start characters: `-`, `_`, `+`, `.`
- No invalid characters: `\`, `/`, `*`, `?`, `"`, `<`, `>`, `|`, ` `, `,`, `#`, `:`
- Lowercase only
- Cannot be `.` or `..`
- Maximum 255 bytes

## Dependencies

- `fluent/plugin/out_elasticsearch` - Parent class
- `elasticsearch/api` - Elasticsearch API client
- `elasticsearch/xpack` - XPack features (for Elasticsearch < 8.0)

## Usage Example

```ruby
<match logs.**>
  @type elasticsearch_data_stream
  data_stream_name my-application-logs
  data_stream_ilm_name my-logs-policy
  data_stream_template_name my-logs-template
  
  # Elasticsearch connection settings
  host elasticsearch.example.com
  port 9200
</match>
```

## Registration

Registered as: `elasticsearch_data_stream`

```ruby
Fluent::Plugin.register_output('elasticsearch_data_stream', self)
```