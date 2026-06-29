# Oj Serializer Plugin Documentation

## Purpose
Provides a JSON serializer implementation for Fluent/Fluentd plugins using the Oj (Optimized JSON) library. This serializer handles conversion between Ruby objects (Hash) and JSON strings with improved performance.

## Exports

### Classes
- **`Fluent::Plugin::Serializer::Oj`**: JSON serializer class that wraps the Oj library
  - Includes `TRANSPORT_CLASS::Transport::Serializer::Base` mixin for transport layer compatibility

## Functions/Methods

### `load(string, options={})`
Deserializes a JSON string into a Ruby Hash.
- **Parameters:**
  - `string`: JSON string to deserialize
  - `options`: Optional hash for Oj parsing options
- **Returns:** Ruby Hash object

### `dump(object, options={})`
Serializes a Ruby Hash into a JSON string.
- **Parameters:**
  - `object`: Ruby object (typically Hash) to serialize
  - `options`: Optional hash for Oj serialization options
- **Returns:** JSON string

## Usage Example

```ruby
require 'fluent/plugin/oj_serializer'

serializer = Fluent::Plugin::Serializer::Oj.new

# Serialize Ruby Hash to JSON
json_string = serializer.dump({name: "test", value: 123})
# => '{"name":"test","value":123}'

# Deserialize JSON to Ruby Hash
hash = serializer.load('{"name":"test","value":123}')
# => {:name=>"test", :value=>123}
```

## Dependencies
- **`oj`**: Optimized JSON parser/serializer library
- **`elasticsearch_compat`**: Local compatibility module for Elasticsearch transport integration