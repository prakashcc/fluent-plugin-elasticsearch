# Test Index Template Documentation

## Purpose
Defines an Elasticsearch index template for testing purposes. This template automatically applies configuration settings and field mappings to any indices matching the pattern `te*`.

## Configuration

### Index Pattern
- **Pattern**: `te*` - Applies to all indices starting with "te"

### Settings
- **number_of_shards**: 1 - Single shard configuration for test indices

### Mappings

#### Type
- **type1**: Document type definition

#### Properties
| Field | Type | Configuration | Description |
|-------|------|---------------|-------------|
| `host_name` | `string` | `not_analyzed` | Hostname field stored as exact value (not tokenized) |
| `created_at` | `date` | Custom format: `EEE MMM dd HH:mm:ss Z YYYY` | Timestamp field with specific date format |

#### Special Settings
- **_source.enabled**: `false` - Source document storage disabled for space optimization

## Usage

### Apply Template
```bash
# PUT request to Elasticsearch
curl -X PUT "localhost:9200/_template/test_template" \
  -H 'Content-Type: application/json' \
  -d @test_index_template.json
```

### Example Matching Indices
- `test`
- `testing`
- `temporary`

## Dependencies
- Elasticsearch cluster (compatible with legacy mapping types)

## Notes
- Uses legacy type mapping (`type1`) - consider updating for Elasticsearch 7.x+
- `_source` disabled may limit reindexing and update capabilities
- Date format expects: `Thu Jan 01 12:00:00 +0000 2024`