## Testing Locally

**TODO: hassle @markj9 to document how to get Gemfile `gem ... :path =>` working.

## Cutting a release

1. Bump the version.rb, note the changes in the changelog, commit
2. `rake tag`
3. `rake publish_gems`