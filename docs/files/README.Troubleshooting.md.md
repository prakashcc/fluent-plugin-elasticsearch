# README.Troubleshooting.md

## Purpose
Troubleshooting guide for the Fluentd Elasticsearch output plugin, covering common issues, configuration problems, and their solutions.

## Exports/Functions/Classes
N/A - This is a documentation file, not code.

## Contents

### Main Troubleshooting Topics

1. **Version Compatibility Issues**
   - Elasticsearch and elasticsearch-ruby client version mismatches
   - Solution: Use compatible versions (e.g., ES 6.x with client 6.x)
   - Validation option: `validate_client_version true`

2. **SSL/TLS Connection Problems**
   - Default TLSv1 configuration may be incompatible with modern Elasticsearch
   - Enable detailed logging:
     ```
     with_transporter_log true
     @log_level debug
     ```
   - Fix: Configure appropriate TLS version:
     ```
     ssl_version TLSv1_2
     # or
     ssl_max_version TLSv1_2
     ssl_min_version TLSv1_2
     ```

3. **Reverse Proxy (nginx) TLS Issues**
   - Stack overflow errors when TLS versions mismatch
   - Ensure Fluentd SSL config matches nginx TLS requirements

4. **Other Topics Covered**
   - Declined logs resubmission behavior
   - Typhoeus gem recommendations
   - Event sending issues on Kubernetes
   - Random 400 errors from Elasticsearch
   - Connection hang issues
   - Index Lifecycle Management configuration
   - Index codec specification
   - Connection timeout issues

## Usage Examples

**Check installed elasticsearch gem version:**
```bash
# td-agent
/usr/sbin/td-agent-gem list elasticsearch

# Fluentd
fluent-gem list elasticsearch
```

**Enable debug logging:**
```
with_transporter_log true
@log_level debug
```

**Configure TLS version:**
```
ssl_version TLSv1_2
```

## Dependencies
- elasticsearch-ruby gem (version must match Elasticsearch server)
- Fluentd or td-agent
- Optional: typhoeus gem
- OpenSSL (for TLS connections)