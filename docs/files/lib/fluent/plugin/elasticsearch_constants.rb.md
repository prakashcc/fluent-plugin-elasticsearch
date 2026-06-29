# elasticsearch_constants.rb

## Purpose
Defines constant values used across Elasticsearch plugin operations in Fluentd. Centralizes common string literals and field names to ensure consistency and avoid magic strings.

## Exports

### Module: `Fluent::Plugin::ElasticsearchConstants`

**Constants:**
- `BODY_DELIMITER` - Line delimiter for bulk operation requests (`"\n"`)
- `UPDATE_OP` - Update operation identifier (`"update"`)
- `UPSERT_OP` - Upsert operation identifier (`"upsert"`)
- `CREATE_OP` - Create operation identifier (`"create"`)
- `INDEX_OP` - Index operation identifier (`"index"`)
- `ID_FIELD` - Document ID field name (`"_id"`)
- `TIMESTAMP_FIELD` - Timestamp field name (`"@timestamp"`)

## Usage Example

```ruby
require 'fluent/plugin/elasticsearch_constants'

class MyElasticsearchPlugin
  include Fluent::Plugin::ElasticsearchConstants
  
  def build_bulk_request(records)
    records.map { |r| r.to_json + BODY_DELIMITER }.join
  end
  
  def operation_type
    INDEX_OP  # returns "index"
  end
  
  def extract_id(record)
    record[ID_FIELD]  # returns record["_id"]
  end
end
```

## Dependencies
- `fluent` (Fluentd core module)