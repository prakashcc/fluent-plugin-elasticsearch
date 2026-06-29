# test/helper.rb

## Purpose
Test helper file that configures the testing environment for the project. Sets up code coverage tracking, encoding configuration, and test framework dependencies.

## Configuration

### Code Coverage (SimpleCov)
- Starts SimpleCov for code coverage reporting
- Filters to only track files in `/lib` directory
- Excludes other directories from coverage metrics

### Encoding Setup
- Sets default internal and external encoding to UTF-8 at exit
- Positioned after SimpleCov but before test/unit to prevent encoding conflicts
- Handles potential UTF-8 characters in git data when using coverage tools

### Test Framework Setup
- Loads `test/unit` for unit testing
- Loads `fluent/test` for Fluentd plugin testing
- Configures WebMock to intercept HTTP requests
- Disables external network connections during tests

## Dependencies
- **simplecov** - Code coverage analysis
- **test/unit** - Ruby testing framework
- **fluent/test** - Fluentd testing utilities
- **webmock/test_unit** - HTTP request stubbing/mocking

## Usage
Include this file at the top of test files:

```ruby
require_relative 'helper'

class MyPluginTest < Test::Unit::TestCase
  # Tests run with coverage tracking and mocked HTTP
end
```