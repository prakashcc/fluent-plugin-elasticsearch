# Elasticsearch GenID Plugin Documentation

## Purpose
A Fluentd filter plugin that generates consistent hash IDs for records, primarily for use with Elasticsearch to ensure idempotent indexing and deduplication.

## Exports/Classes
- **Filter Type**: `elasticsearch_genid`
- Fluentd filter plugin that adds hash-based IDs to log records

## Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `hash_id_key` | String | `_hash` | Key name for storing generated hash |
| `include_tag_in_seed` | Boolean | `false` | Include tag in hash seed |
| `include_time_in_seed` | Boolean | `false` | Include timestamp in hash seed |
| `use_record_as_seed` | Boolean | `false` | Use record fields in hash seed |
| `use_entire_record` | Boolean | `false` | Use complete record in hash seed |
| `record_keys` | Array | `[]` | Specific record keys for hash generation |
| `separator` | String | `_` | Separator for concatenating seed values |
| `hash_type` | String | `sha1` | Hash algorithm (md5, sha1, sha256, sha512) |

## Usage Examples

### Basic Configuration
```xml
<filter>
  @type elasticsearch_genid
  hash_id_key _hash
</filter>
```

### Using Specific Record Keys
```xml
<filter>
  @type elasticsearch_genid
  hash_id_key _id
  use_record_as_seed true
  record_keys request_id,pipeline_id
  separator |
</filter>
```

### Complete Record Hashing
```xml
<filter the.awesome.your.routing.tag>
  @type elasticsearch_genid
  use_entire_record true
  hash_type sha256
  hash_id_key _hash
  include_time_in_seed true
  include_tag_in_seed true
</filter>
```

## Dependencies
- **Fluentd**: Core logging framework
- **Ruby**: Hash algorithms (MD5, SHA1, SHA256, SHA512)

## Key Features
- Deterministic hash generation for record deduplication
- Multiple hash algorithm support
- Flexible seed composition (tag, time, specific fields, or entire record)
- Configurable output key and separator