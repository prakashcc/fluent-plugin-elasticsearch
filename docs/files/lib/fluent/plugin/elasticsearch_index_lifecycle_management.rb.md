# Elasticsearch Index Lifecycle Management Module

## Purpose
Provides Index Lifecycle Management (ILM) functionality for Fluent Elasticsearch plugins. Handles ILM policy creation, verification, and management with support for both Elasticsearch 7.x and 8.x versions.

## Exports

### Module: `Fluent::Plugin::ElasticsearchIndexLifecycleManagement`

#### Constants
- `ILM_DEFAULT_POLICY_PATH` - Path to default ILM policy JSON file (`"default-ilm-policy.json"`)

#### Methods

- **`setup_ilm(enable_ilm, policy_id, ilm_policy, overwrite)`** - Initializes ILM with specified policy
- **`verify_ilm_working()`** - Validates ILM availability and enablement in Elasticsearch
- **`create_ilm_policy(policy_id, ilm_policy, overwrite)`** - Creates/updates ILM policy
- **`xpack_info()`** - Retrieves X-Pack information from Elasticsearch
- **`get_ilm_policy()`** - Fetches ILM policy (version-aware)
- **`ilm_policy_exists?(policy_id)`** - Checks if policy exists
- **`ilm_policy_put(policy_id, policy)`** - Installs ILM policy to Elasticsearch
- **`default_policy_payload()`** - Loads default policy from JSON file

## Usage Examples

```ruby
include Fluent::Plugin::ElasticsearchIndexLifecycleManagement

# Setup ILM with default policy
setup_ilm(true, "my-policy")

# Verify ILM is available
verify_ilm_working()

# Check if policy exists
if ilm_policy_exists?("my-policy")
  puts "Policy exists"
end

# Create custom policy
custom_policy = { "policy" => { "phases" => {} } }
create_ilm_policy("custom-policy", custom_policy, true)
```

## Dependencies

- `elasticsearch_compat` (relative require)
- `Elasticsearch` gem (version-specific API calls for 7.x/8.x)
- `elasticsearch-xpack` gem (for X-Pack functionality)
- `Fluent::ConfigError` (error handling)
- `JSON` (policy parsing)

## Error Handling

Raises `Fluent::ConfigError` when:
- X-Pack endpoint unavailable
- ILM not installed, available, or enabled
- Elasticsearch version incompatibility