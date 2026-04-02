# Recipients

Manage recipients within your campaigns.

```ruby
recipients = Mailshake::Recipients.new
```

## Return Types

| Method | Returns |
|--------|---------|
| `add` | `Models::AddRecipientsRequest` |
| `add_status` | `Models::AddedRecipients` |
| `list` | `Models::List` of `Recipient` |
| `get` | `Models::Recipient` |
| `pause` | Hash |
| `unpause` | Hash |
| `unsubscribe` | Hash |

## Add Recipients

Adding recipients is asynchronous. First submit the request, then poll for status:

```ruby
# Add by email addresses
result = recipients.add(
  campaign_id: 42,
  addresses: [
    { email_address: "alice@example.com", first_name: "Alice" },
    { email_address: "bob@example.com", first_name: "Bob" }
  ]
)

# Or add by email list
result = recipients.add(
  campaign_id: 42,
  list_of_emails: "alice@example.com\nbob@example.com"
)

# Or add by CSV
result = recipients.add(
  campaign_id: 42,
  csv_data: "email,first_name\nalice@example.com,Alice\nbob@example.com,Bob"
)

# Check status
status = recipients.add_status(status_id: result.check_status_id)
status.is_finished  # => true/false
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `campaign_id` | Integer | Target campaign (required) |
| `addresses` | Array | Array of address hashes |
| `list_of_emails` | String | Newline-separated emails |
| `csv_data` | String | CSV-formatted data |
| `add_as_new_list` | Boolean | Add as a new list |
| `truncate_extra_fields` | Boolean | Ignore extra CSV fields |

## List Recipients

```ruby
list = recipients.list(campaign_id: 42)
list.each { |r| puts "#{r.full_name} <#{r.email_address}>" }

recipients.list(campaign_id: 42, filter: "active", search: "alice")
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `campaign_id` | Integer | Campaign to list from (required) |
| `filter` | String | Filter by status |
| `search` | String | Search by name/email |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |

## Get a Recipient

```ruby
recipient = recipients.get(recipient_id: 100)
recipient.email_address  # => "alice@example.com"
recipient.full_name      # => "Alice Smith"
recipient.is_paused      # => false

# Or look up by campaign + email
recipients.get(campaign_id: 42, email_address: "alice@example.com")
```

## Pause / Unpause

```ruby
recipients.pause(campaign_id: 42, email_address: "alice@example.com")
recipients.unpause(campaign_id: 42, email_address: "alice@example.com")
```

## Unsubscribe

```ruby
recipients.unsubscribe(email_addresses: ["alice@example.com", "bob@example.com"])
```
