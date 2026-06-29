# Rakefile Documentation

## Purpose
Defines Rake tasks for building, testing, and managing the Ruby gem project. Sets up automated testing and establishes the default task behavior.

## Dependencies
- `bundler/gem_tasks` - Provides standard gem management tasks (build, install, release)
- `rake/testtask` - Enables test task creation and configuration

## Tasks

### `test`
Runs the test suite with the following configuration:
- **Test files**: Matches pattern `test/**/test_*.rb`
- **Load path**: Includes `test` directory
- **Verbose mode**: Enabled (shows detailed test output)
- **Warnings**: Disabled

### `default`
Executes the `test` task when running `rake` without arguments.

## Usage Examples

```bash
# Run all tests (default task)
rake

# Explicitly run tests
rake test

# Run gem tasks (provided by Bundler)
rake build    # Build gem
rake install  # Install gem locally
rake release  # Release gem to RubyGems
```