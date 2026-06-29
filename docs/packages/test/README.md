# Test

The `test` directory contains the complete testing infrastructure for the Fluentd Elasticsearch plugin project. It ensures code quality, correctness, and reliability through comprehensive automated testing of all plugin components and features.

## Structure

### Core Test Infrastructure
- **`helper.rb`** - Test environment setup and configuration, loads necessary dependencies and provides shared utilities for the entire test suite
- **`test_log-ext.rb`** - Unit tests for logging extension functionality

### Plugin Test Suite (`test/plugin/`)
Comprehensive test coverage for all major plugin components:

#### Plugin Tests
- **`test_in_elasticsearch.rb`** - Input plugin tests for reading data from Elasticsearch
- **`test_out_elasticsearch.rb`** - Core output plugin tests for writing data to Elasticsearch
- **`test_out_elasticsearch_dynamic.rb`** - Dynamic output plugin configuration tests
- **`test_out_elasticsearch_data_stream.rb`** - Data stream functionality tests

#### Feature Tests
- **`test_filter_elasticsearch_genid.rb`** - Filter plugin tests for generating unique IDs
- **`test_elasticsearch_error_handler.rb`** - Error handling and retry logic tests
- **`test_elasticsearch_fallback_selector.rb`** - Fallback mechanism tests
- **`test_elasticsearch_tls.rb`** - TLS/SSL connection and security tests
- **`test_elasticsearch_index_lifecycle_management.rb`** - ILM (Index Lifecycle Management) tests
- **`test_oj_serializer.rb`** - JSON serialization tests using the Oj library

#### Test Fixtures
- **JSON Templates** - `test_template.json`, `test_index_template.json`, `test_alias_template.json`, `test_index_alias_template.json` for validating template processing and index configuration
- **Mock Data** - `mock_chunk.dat` for simulating data streaming scenarios

## Purpose

This testing infrastructure validates that the plugin correctly interacts with Elasticsearch across different configurations, handles edge cases gracefully, and maintains expected behavior through unit and integration tests.