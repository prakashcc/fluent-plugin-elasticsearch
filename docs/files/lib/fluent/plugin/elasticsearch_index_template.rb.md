# elasticsearch_index_template.rb

## Purpose
Provides functionality for managing Elasticsearch index templates in Fluentd plugins, including template installation, validation, ILM (Index Lifecycle Management) configuration, and retry logic for Elasticsearch operations.

## Module

### `Fluent::ElasticsearchIndexTemplate`
Mixin module for Elasticsearch template management operations.

## Functions

### Template Management
- **`get_template(template_file)`** - Loads and parses template JSON from file
- **`get_custom_template(template_file, customize_template)`** - Loads template with custom key-value replacements
- **`template_exists?(name, host = nil)`** - Checks if template exists (supports legacy and new template APIs)
- **`template_put(name, template, host = nil)`** - Creates/updates template
- **`template_install(...)`** - Installs template with optional ILM settings
- **`template_custom_install(...)`** - Installs customized template with optional ILM settings
- **`get_template_name(enable_ilm, template_name, deflector_alias_name)`** - Returns appropriate template name

### ILM Support
- **`inject_ilm_settings_to_template(...)`** - Injects ILM settings into template configuration

### Utility Functions
- **`host_unreachable_exceptions`** - Returns version-specific unreachable host exceptions
- **`retry_operate(max_retries, fail_on_retry_exceed, catch_trasport_exceptions)`** - Retries operations with exponential backoff
- **`indexcreation(index_name, host = nil)`** - Creates an index

## Usage Examples

```ruby
# Include module in plugin class
include Fluent::ElasticsearchIndexTemplate

# Install template
template_install(
  'my-template',
  '/path/to/template.json',
  overwrite: true,
  enable_ilm: true,
  deflector_alias_name: 'logs-alias',
  ilm_policy_id: 'my-policy'
)

# Check if template exists
if template_exists?('my-template')
  log.info "Template found"
end

# Retry operation with error handling
retry_operate(5) do
  client.indices.create(index: 'my-index')
end
```

## Dependencies
- `fluent/error` - Fluentd error handling
- `./elasticsearch_error` - Custom Elasticsearch errors
- `JSON` - Template parsing
- Elasticsearch client (via `client()` method from including class)