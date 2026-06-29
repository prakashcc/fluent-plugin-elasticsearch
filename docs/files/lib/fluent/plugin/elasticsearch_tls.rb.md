# ElasticsearchTLS Module Documentation

## Purpose
Provides TLS/SSL version configuration and validation for Elasticsearch plugins in Fluentd. Handles OpenSSL version compatibility and manages TLS protocol version settings.

## Exports

### Module: `Fluent::Plugin::ElasticsearchTLS`

**Constants:**
- `SUPPORTED_TLS_VERSIONS` - Array of supported TLS versions (includes TLSv1_3 if OpenSSL supports it)
- `DEFAULT_VERSION` - Default TLS version (`:TLSv1_2`)

**Submodule: `ElasticsearchTLSParams`**
- Config parameters for TLS settings:
  - `ssl_version` - TLS version to use (default: `:TLSv1_2`)
  - `ssl_min_version` - Minimum TLS version (default: `nil`)
  - `ssl_max_version` - Maximum TLS version (default: `nil`)

**Methods:**
- `set_tls_minmax_version_config(ssl_version, ssl_max_version, ssl_min_version)` - Configures TLS version range based on OpenSSL capabilities

## Usage Examples

```ruby
# Include in a plugin class
class MyElasticsearchPlugin
  include Fluent::Plugin::ElasticsearchTLS
  
  def configure(conf)
    super
    # Configure TLS settings
    tls_opts = set_tls_minmax_version_config(
      @ssl_version,
      @ssl_max_version, 
      @ssl_min_version
    )
    # => Returns: {max_version: OpenSSL::SSL::TLS1_3_VERSION, min_version: OpenSSL::SSL::TLS1_2_VERSION}
    # or: {version: :TLSv1_2} on older OpenSSL
  end
end
```

## Dependencies
- `openssl` - OpenSSL library for TLS/SSL support
- `fluent/configurable` - Fluentd configuration DSL
- `fluent/config/error` - Fluentd error handling

## Notes
- Automatically detects OpenSSL capabilities (min/max version vs single version)
- Defaults to TLSv1.2-1.3 range when min/max versions not specified
- Validates that min and max versions are set together
- Falls back to `ssl_version` parameter on older OpenSSL versions