# Error Handling

The gem provides a hierarchy of exception classes for handling different types of API errors.

## Exception Hierarchy

```
Mailshake::Error
├── Mailshake::ConfigurationError
├── Mailshake::AuthenticationError
└── Mailshake::APIError
    ├── Mailshake::ValidationError
    ├── Mailshake::NotFoundError
    └── Mailshake::RateLimitError
```

## Error Types

| Error | HTTP Status | When |
|-------|-------------|------|
| `ConfigurationError` | -- | API key is missing or invalid |
| `AuthenticationError` | 401 | API key is rejected |
| `ValidationError` | 400 / 422 | Invalid parameters |
| `NotFoundError` | 404 | Resource not found |
| `RateLimitError` | 429 | Too many requests |
| `APIError` | Other | General server errors |

## Error Attributes

```ruby
# All API errors
error.message        # Human-readable message
error.status_code    # HTTP status code
error.response_body  # Raw response body

# ValidationError
error.errors         # Hash of field-specific errors

# RateLimitError
error.retry_after    # Seconds to wait before retrying
```

## Example

```ruby
begin
  campaigns = Mailshake::Campaigns.new
  campaigns.get(campaign_id: 999)
rescue Mailshake::AuthenticationError => e
  puts "Bad API key: #{e.message}"
rescue Mailshake::NotFoundError => e
  puts "Campaign not found: #{e.message}"
rescue Mailshake::RateLimitError => e
  sleep(e.retry_after)
  retry
rescue Mailshake::ValidationError => e
  puts "Invalid input: #{e.errors}"
rescue Mailshake::APIError => e
  puts "API error (#{e.status_code}): #{e.message}"
rescue Mailshake::ConfigurationError => e
  puts "Setup issue: #{e.message}"
end
```

## Best Practice

Rescue specific errors first (most specific to least specific), since `APIError` is the parent of `ValidationError`, `NotFoundError`, and `RateLimitError`.
