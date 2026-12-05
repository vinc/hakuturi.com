source "https://rubygems.org"

git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby "3.2.11"

gem "rails", "~> 7.0.8"
gem "sprockets-rails"

gem "bootsnap", ">= 1.1.0", require: false
gem "jbuilder", "~> 2.5"
gem "pg", ">= 0.18", "< 2.0"
gem "puma", "~> 7.2"
gem "sass-rails", "~> 6.0"
gem "turbolinks", "~> 5"
gem "terser"
gem "json", "~> 2.21" # json 3 drops quirks_mode, still used by Rails 7.0

group :development, :test do
  gem "byebug"
end

group :development do
  gem "annotate"
  gem "listen", "~> 3.3"
  gem "rubocop", require: false
  gem "spring"
  gem "web-console", ">= 4.1.0"
end

gem "devise"
gem "devise-bootstrap-views", "~> 1.0"
gem "font-awesome-rails"
gem "gepub"
gem "kaminari"
gem "meta-tags"
gem "metainspector"
gem "pundit"
gem "redcarpet"
gem "textacular", "~> 5.6"
