# Elasticsearch Index Lifecycle Management Test Documentation

## Purpose
Tests the Elasticsearch Index Lifecycle Management (ILM) functionality in the Fluent plugin. Verifies ILM policy operations including checking availability, existence, and creation of ILM policies across different Elasticsearch versions.

## Test Class
- **`TestElasticsearchIndexLifecycleManagement`**: Unit test class that includes the `Fluent::Plugin::ElasticsearchIndexLifecycleManagement` module

## Key Test Methods

### Setup & Helpers
- **`setup`**: Initializes test environment, checks gem version requirements, and mocks client/logger
- **`elasticsearch_version`**: Returns appropriate Elasticsearch version based on transport class
- **`elasticsearch_miscellaneous_content_type?`**: Checks if ES version >= 9.0.0 (content-type handling)
- **`ilm_existence_endpoint(policy_id)`**: Generates version-specific endpoint for checking policy existence
- **`ilm_creation_endpoint(policy_id)`**: Generates endpoint for policy creation
- **`stub_elastic_info(url, version)`**: Stubs Elasticsearch info endpoint responses

### Test Cases
- **`test_xpack_info`**: Verifies X-Pack information retrieval and ILM feature availability
- **`test_verify_ilm_working`**: Confirms ILM functionality is operational
- **`test_ilm_policy_doesnt_exists`**: Tests detection of non-existent ILM policies
- **`test_ilm_policy_exists`**: Tests detection of existing ILM policies
- **`test_create_ilm_policy`**: Verifies ILM policy creation with proper request formatting

## Dependencies
```ruby
require 'elasticsearch'
require 'fluent/plugin/elasticsearch_index_lifecycle_management'
require 'elasticsearch/xpack'  # for ES < 7.14.0
```

## Usage Example
```ruby
# Run specific test
ruby test/plugin/test_elasticsearch_index_lifecycle_management.rb -n test_create_ilm_policy

# Test checks ILM policy creation with rollover settings
# Policy includes: max_size: 50gb, max_age: 30d
```

## Version Requirements
- Elasticsearch Ruby client >= 7.4.0 required for ILM support
- Elasticsearch X-Pack gem needed for versions < 7.14.0