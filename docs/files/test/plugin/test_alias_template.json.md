# test_alias_template.json

## Purpose
Template configuration file for testing Elasticsearch index alias functionality. Defines an index template pattern with associated alias settings.

## Structure

### Root Properties
- **`order`** (`number`): Template priority order (5)
- **`template`** (`string`): Index pattern matching rule with placeholder variables
- **`settings`** (`object`): Empty index settings configuration
- **`mappings`** (`object`): Empty field mappings configuration
- **`aliases`** (`object`): Alias definitions for matching indices

### Template Pattern
- Pattern: `--index_prefix-----appid---*`
- Uses placeholder variables that should be replaced at runtime:
  - `--index_prefix--`: Index name prefix
  - `--appid--`: Application identifier

### Alias Configuration
- **`--appid---alias`**: Creates an alias using the application ID placeholder

## Usage Example

```javascript
// This template would match indices like:
// myprefix-app123-2024-01
// logs-service456-data

// And create corresponding aliases:
// app123-alias
// service456-alias
```

## Dependencies
- Elasticsearch index template API
- Requires variable substitution mechanism for placeholders

## Notes
- Empty `settings` and `mappings` indicate this is a minimal test configuration
- The double-dash placeholder format (`--variable--`) suggests a custom templating system
- Order value of 5 determines precedence when multiple templates match the same index