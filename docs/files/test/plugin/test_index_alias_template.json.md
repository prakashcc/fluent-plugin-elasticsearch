# test_index_alias_template.json

## Purpose
Index template configuration file for testing Elasticsearch index alias functionality. Defines a template pattern that automatically creates an alias for matching indices.

## Structure

### Properties
- **`priority`**: `105` - Template application priority (higher values take precedence)
- **`index_patterns`**: `"--index_prefix-----appid---*"` - Pattern matching indices with placeholder variables for prefix and appid
- **`template`**: Template configuration object
  - **`settings`**: `{}` - Empty index settings (can be customized)
  - **`mappings`**: `{}` - Empty field mappings (can be customized)
  - **`aliases`**: Alias definitions
    - **`--appid---alias`**: `{}` - Creates an alias with appid placeholder

## Usage

### Example
When an index matching the pattern is created:
```
Index created: myprefix-myapp-001
Alias automatically created: myapp-alias → myprefix-myapp-001
```

### Integration
This template should be loaded into Elasticsearch before creating test indices:
```bash
PUT _index_template/test_alias_template
<contents of this file>
```

## Dependencies
- Elasticsearch cluster (version supporting index templates with `template` structure, 7.8+)
- Placeholder replacement mechanism for `--index_prefix--` and `--appid--` tokens

## Notes
- Empty `settings` and `mappings` objects allow for flexibility in test scenarios
- Template is designed for automated testing of index alias creation