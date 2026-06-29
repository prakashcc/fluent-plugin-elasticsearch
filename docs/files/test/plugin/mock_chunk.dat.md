# mock_chunk.dat

## Purpose
Binary test data file containing serialized mock log entries used for testing plugin functionality. Contains sample structured data with repeating patterns and metadata fields.

## Format
Binary data file (not human-readable) with serialized/encoded content that appears to contain:
- Repeated data chunks with timestamp markers (`��bV�`)
- Field identifiers: `aaa`, `bbb`, `ccc`, `log_path`
- UUID/hash-like strings (e.g., `8464F80800594F80A082945F26581B33`)
- File path references: `/opt/apps/es_data/mock_data/mock.dat`

## Structure Pattern
Each record appears to follow this structure:
```
[binary marker] → field:aaa → UUID → field:bbb → repeated UUIDs → field:ccc → UUID pairs → log_path → file path
```

## Usage
Used in plugin test suites to:
- Validate data parsing/deserialization
- Test chunk processing functionality
- Verify plugin handling of binary data formats
- Simulate log file ingestion scenarios

## Dependencies
- Test framework expecting this specific data format
- Plugin implementation that reads/parses this binary format

## Notes
- Contains 14+ repeated record entries
- Each entry uses unique UUID identifiers
- File size: ~7KB of binary data
- Should not be manually edited (binary format)