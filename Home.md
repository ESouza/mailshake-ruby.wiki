# mailshake-ruby

A Ruby wrapper for the [Mailshake](https://mailshake.com) API (v2017-04-01). Manage email outreach campaigns, recipients, leads, activity tracking, and webhooks with an idiomatic Ruby interface.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Models](Models)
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
result = campaigns.list
result.each { |campaign| puts campaign.title }

# All responses are model objects with snake_case accessors
campaign = campaigns.get(campaign_id: 1)
campaign.title            # => "Q2 Outreach"
campaign.sender.from_name # => "Sales Team"
```

## Requirements

- Ruby >= 2.7.0
- A [Mailshake](https://mailshake.com) account with an API key
