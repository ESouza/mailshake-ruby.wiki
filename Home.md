# mailshake-ruby

A Ruby wrapper for the [Mailshake](https://mailshake.com) API (v2017-04-01). Manage email outreach campaigns, recipients, leads, activity tracking, and webhooks with an idiomatic Ruby interface.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Campaigns](Campaigns)
- [Recipients](Recipients)
- [Activity Tracking](Activity-Tracking)
- [Leads](Leads)
- [Team & Senders](Team-and-Senders)
- [Webhooks (Push)](Webhooks)
- [Error Handling](Error-Handling)
- [Pagination](Pagination)

## Quick Start

```ruby
# 1. Install
gem install mailshake-ruby

# 2. Configure
Mailshake.configure do |config|
  config.api_key = ENV['MAILSHAKE_API_KEY']
end

# 3. Use
campaigns = Mailshake::Campaigns.new
campaigns.list
```

## Requirements

- Ruby >= 2.7.0
- A [Mailshake](https://mailshake.com) account with an API key
