source "https://rubygems.org"
gemspec
gem "minitest"
gem "rake"

# bulldogger needs Ruby 4.0. Gemfile.lock is not committed, so each Ruby
# resolves its own set, and the tests that need bulldogger skip without it.
group :test do
  gem "hegeltest", "0.2.0"
  if RUBY_VERSION >= "4.0"
    gem "bulldogger", "0.3.1"
    gem "debug", "1.11.1"
  end
end

# rbs-inline writes sig/generated from the type comments in lib/, and Steep
# checks lib/ against it.
group :types do
  gem "rbs-inline", "0.14.0", require: false
  gem "steep", "2.1.0", require: false
end
