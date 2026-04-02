# Configuration

## Setup

```ruby
Mailshake.configure do |config|
  config.api_key = ENV['MAILSHAKE_API_KEY']
end
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `api_key` | String | `nil` (required) | Your Mailshake API key |
| `base_url` | String | `https://api.mailshake.com/2017-04-01` | API base URL |
| `timeout` | Integer | `30` | Request timeout in seconds |

## Overriding Defaults

```ruby
Mailshake.configure do |config|
  config.api_key  = ENV['MAILSHAKE_API_KEY']
  config.base_url = "https://api.mailshake.com/2017-04-01"
  config.timeout  = 60
end
```

## Validating Configuration

```ruby
config = Mailshake.configuration
config.valid?               # => true if api_key is present
config.missing_credentials  # => [] or ["api_key"]
```

A `Mailshake::ConfigurationError` is raised if you attempt API calls without setting an API key.

## Resetting

```ruby
Mailshake.reset!  # Clears configuration and cached client
```

## Authentication

The gem uses HTTP Basic Authentication. Your API key is sent as the username with an empty password, encoded in Base64:

```
Authorization: Basic <base64("api_key:")>
```

This is handled automatically -- just set `config.api_key` and all requests are authenticated.

## Account Info

```ruby
client = Mailshake.client
client.me  # => { teamID: 1, email: "you@example.com", ... }
```
