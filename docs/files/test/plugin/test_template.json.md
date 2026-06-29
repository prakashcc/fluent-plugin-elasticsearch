# test_template.json

## Purpose
Elasticsearch index template configuration file for testing purposes. Defines mappings and settings for indices matching the pattern `te*`.

## Configuration Details

### Template Pattern
- **Pattern**: `te*` - Applies to all indices starting with "te"

### Index Settings
- **number_of_shards**: 1 - Single shard configuration for test environment

### Mappings

#### Type: `type1`
- **_source.enabled**: `false` - Source document storage disabled

#### Properties

| Field | Type | Configuration |
|-------|------|---------------|
| `host_name` | string | `index: "not_analyzed"` - Exact match indexing |
| `created_at` | date | `format: "EEE MMM dd HH:mm:ss Z YYYY"` - Custom date format |

## Usage Example

```bash
# Apply template to Elasticsearch
curl -XPUT 'localhost:9200/_template/test_template' -d @test_template.json

# Create matching index (automatically uses template)
curl -XPUT 'localhost:9200/test_index'
```

## Dependencies
- Elasticsearch cluster (compatible with legacy type-based mappings)
- Note: Uses deprecated mapping types (`type1`) - compatible with Elasticsearch < 7.x