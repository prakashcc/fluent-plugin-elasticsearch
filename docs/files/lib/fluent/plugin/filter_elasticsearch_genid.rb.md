# Elasticsearch GenID Filter Plugin

## Purpose
A Fluentd filter plugin that generates unique IDs or deterministic hashes for Elasticsearch records. It can create random UUIDs or hash-based IDs from record data, useful for deduplication and document identification in Elasticsearch.

## Exports

### Classes
- **`ElasticsearchGenidFilter`** - Main filter class that extends `Fluent::Plugin::Filter`
  - Registered as: `elasticsearch_genid`

## Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `hash_id_key` | string | `"_hash"` | Field name for the generated ID |
| `include_tag_in_seed` | bool | `false` | Include Fluentd tag in hash seed |
| `include_time_in_seed` | bool | `false` | Include timestamp in hash seed |
| `use_record_as_seed` | bool | `false` | Use record data to generate hash |
| `use_entire_record` | bool | `false` | Use all record fields for hash |
| `record_keys` | array | `[]` | Specific fields to use for hash seed |
| `separator` | string | `"_"` | Separator for concatenating seed values |
| `hash_type` | enum | `:sha1` | Hash algorithm (md5, sha1, sha256, sha512) |

## Methods

### Public Methods
- **`configure(conf)`** - Validates configuration and sets up filter method aliasing
- **`filter(tag, time, record)`** - Safety placeholder (aliased at runtime)
- **`filter_simple(tag, time, record)`** - Generates random UUID
- **`filter_seed_as_record(tag, time, record)`** - Generates deterministic hash from record data
- **`encode_hash(type, seed)`** - Creates hash digest based on specified algorithm

## Usage Examples

### Random UUID Generation
```ruby
<filter **>
  @type elasticsearch_genid
  hash_id_key _id
</filter>
```

### Deterministic Hash from Specific Fields
```ruby
<filter **>
  @type elasticsearch_genid
  hash_id_key doc_id
  use_record_as_seed true
  record_keys ["user_id", "timestamp"]
  hash_type sha256
</filter>
```

### Hash with Tag and Time
```ruby
<filter **>
  @type elasticsearch_genid
  use_record_as_seed true
  include_tag_in_seed true
  include_time_in_seed true
  use_entire_record true
  hash_type md5
</filter>
```

## Dependencies
- `securerandom` - Random UUID generation
- `base64` - Base64 encoding of hashes
- `digest` - Hash algorithms (MD5, SHA1, SHA256, SHA512)
- `fluent/plugin/filter` - Fluentd filter plugin base class