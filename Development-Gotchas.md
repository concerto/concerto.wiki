# Development Gotchas

### Bundler error: fetcher.rb:174:in `load': marshal data too short (ArgumentError)

As of 2/19/13, this is for some reason caused by rubygems.org. As per [this Bundler issue](https://github.com/carlhuda/bundler/issues/2015), changing the line at the top of the Gemfile from `source 'http://rubygems.org'` to `source 'https://rubygems.org'` seems to fix the issue.