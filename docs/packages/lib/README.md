# lib

The `lib` directory contains the complete implementation of the Fluent/Fluentd plugin suite for Elasticsearch integration. It serves as the main library package that enables seamless data streaming, indexing, and retrieval between Fluentd's logging pipeline and Elasticsearch clusters.

## Structure

### lib/fluent
Root namespace for all Fluentd-related components.

### lib/fluent/plugin
Core plugin implementations and supporting infrastructure for Elasticsearch integration. This directory provides:

- **Output Plugins**: Three specialized plugins for sending data to Elasticsearch
  - `out_elasticsearch.rb` - Standard indexing with buffering and retry logic
  - `out_elasticsearch_dynamic.rb` - Dynamic index routing based on record content
  - `out_elasticsearch_data_stream.rb` - Native Elasticsearch data streams support

- **Input Plugin**: `in_elasticsearch.rb` for querying and reading data from Elasticsearch

- **Filter Plugin**: `filter_elasticsearch_genid.rb` for automatic document ID generation

- **Infrastructure Modules**: Production-grade supporting functionality
  - Error handling and recovery mechanisms
  - Connection management with failover and sniffer capabilities
  - TLS/SSL security configuration
  - Elasticsearch version compatibility layer
  - Index Lifecycle Management (ILM) integration
  - Index template management
  - Optimized serialization utilities
  - Shared constants and configuration

Together, these components form a robust, enterprise-ready solution for bi-directional data flow between Fluentd and Elasticsearch.