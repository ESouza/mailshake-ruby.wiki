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
    ├── Mailshake::RateLimitError
    ├── Mailshake::LimitReachedError
    └── Mailshake::MonthlyRecipientLimitError
```

## Error Types

| Error | HTTP Status | When |
|-------|-------------|------|
| `ConfigurationError` | -- | API key is missing or invalid |
| `AuthenticationError` | 401 | API key is rejected |
| `ValidationError` | 400 / 422 | Invalid parameters |
| `NotFoundError` | 404 | Resource not found |
| `RateLimitError` | 429 | Too many requests (HTTP-level) |
| `LimitReachedError` | Any | Hourly quota units exhausted |
| `MonthlyRecipientLimitError` | Any | Monthly recipient cap exceeded |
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

# LimitReachedError
error.retry_after    # ISO timestamp when quota resets (e.g. "2026-04-02T16:00:00Z")
```

## API Quota Limits

The Mailshake API uses a **quota unit system**. Each operation consumes a specific number of units from your hourly allowance:

| Operation | Units |
|-----------|-------|
| Activity: Sent | 1 |
| Activity: Opens | 2 |
| Activity: Clicks | 3 |
| Campaigns: Pause | 5 |
| Leads: Close / Ignore / Reopen | 5 |
| Activity: CreatedLeads / LeadStatusChanges | 5 |
| Campaigns: List, Recipients: List | 10 |
| Recipients: Unpause | 10 |
| Activity: Replies | 10 |
| Campaigns: Export | 20 + 5 per campaign |
| Recipients: Add | 20 + 1 per recipient |
| Leads: Create | 25 |
| Campaigns: Unpause | 25 |
| Push: Create | 100 |
| All other operations | 1 |

When your hourly quota is exhausted, the API returns a `limit_reached` error code. The gem raises `LimitReachedError` with a `retry_after` timestamp indicating when your quota resets.

There is also a separate **monthly recipient limit** that caps how many new recipients you can add via the API each month (resets on the 1st). Exceeding it raises `MonthlyRecipientLimitError`.

## Example

```ruby
begin
  campaigns = Mailshake::Campaigns.new
  campaigns.get(campaign_id: 999)
rescue Mailshake::AuthenticationError => e
  puts "Bad API key: #{e.message}"
rescue Mailshake::NotFoundError => e
  puts "Campaign not found: #{e.message}"
rescue Mailshake::LimitReachedError => e
  puts "Quota exhausted, resets at: #{e.retry_after}"
  # Wait and retry
rescue Mailshake::MonthlyRecipientLimitError => e
  puts "Monthly recipient cap hit: #{e.message}"
rescue Mailshake::RateLimitError => e
  sleep(e.retry_after.to_i)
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

Rescue specific errors first (most specific to least specific), since `APIError` is the parent of `ValidationError`, `NotFoundError`, `RateLimitError`, `LimitReachedError`, and `MonthlyRecipientLimitError`.
