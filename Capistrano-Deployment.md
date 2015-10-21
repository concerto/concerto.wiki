Capistrano can be used to deploy Concerto though you may need to tweak the deploy.rb file.  It's recommended to use the apt-get packages to install/update concerto.

You'll need to add the following to your Gemfile.local and then run bundle install.
```
group :development do
  gem "capistrano"
  gem "capistrano-bundler"
  gem "capistrano-rails"
  gem "capistrano-passenger"
  gem "capistrano-rvm"
end
```

By default cap deploys the latest release, however you can specify which branch you want, just specify it as a parameter: `cap -S branch="master" deploy`.
