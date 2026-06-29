# default-ilm-policy.json

## Purpose
Defines the default Index Lifecycle Management (ILM) policy for Elasticsearch indices managed by Fluentd. This policy automates index rollover based on size and age thresholds.

## Structure

### Policy Configuration
- **Phase**: `hot` - Active indices receiving writes
- **Actions**: 
  - `rollover` - Automatically creates a new index when conditions are met
    - `max_size`: 50GB - Triggers rollover when index reaches this size
    - `max_age`: 30 days - Triggers rollover after this time period

## Usage

This policy is typically applied to Elasticsearch indices to:
- Prevent indices from growing too large
- Maintain manageable index sizes for optimal performance
- Automatically rotate indices based on time or size

When either condition is met (size ≥ 50GB **OR** age ≥ 30 days), a new index is created and write operations are redirected to it.

## Dependencies
- Elasticsearch 6.6+ (ILM feature required)
- Fluentd Elasticsearch output plugin

## Notes
This is a baseline policy containing only the "hot" phase. Additional phases (warm, cold, delete) can be added for more advanced lifecycle management.