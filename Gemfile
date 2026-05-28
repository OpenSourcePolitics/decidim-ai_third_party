# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem's dependencies in decidim-ai_third_party.gemspec
gemspec

gem "rake", "~> 13.2"

gem "rspec", "~> 3.13"

gem "rubocop", "~> 1.78"

gem "decidim-ai", git: "https://github.com/OpenSourcePolitics/decidim-module-ai.git", branch: "bump/0.31_third_party_service"

group :test do
  gem "byebug"
  gem "decidim-dev", "~> 0.31.0"
  gem "webmock"
end
