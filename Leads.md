# Leads

Manage leads generated from your campaigns.

```ruby
leads = Mailshake::Leads.new
```

## List Leads

```ruby
leads.list
leads.list(campaign_id: 42, status: "open")
leads.list(assigned_to_email_address: "rep@company.com", search: "alice")
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `campaign_id` | Integer | Filter by campaign |
| `status` | String | Filter by status (`open`, `closed`, `ignored`) |
| `assigned_to_email_address` | String | Filter by assignee |
| `search` | String | Search by name/email |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |

## Get a Lead

```ruby
leads.get(lead_id: 99)

# Or look up by other identifiers
leads.get(recipient_id: 100)
leads.get(campaign_id: 42, email_address: "alice@example.com")
```

## Create Leads

```ruby
# By email addresses
leads.create(campaign_id: 42, email_addresses: ["alice@example.com"])

# By recipient IDs
leads.create(campaign_id: 42, recipient_ids: [100, 101])
```

## Update Lead Status

```ruby
# Close a lead
leads.close(lead_id: 99)
leads.close(lead_id: 99, status: "won")

# Can also identify by campaign + email
leads.close(campaign_id: 42, email_address: "alice@example.com")

# Ignore a lead
leads.ignore(lead_id: 99)

# Reopen a lead
leads.reopen(lead_id: 99)
```

All status methods accept these identifiers:

| Name | Type | Description |
|------|------|-------------|
| `lead_id` | Integer | Lead ID |
| `recipient_id` | Integer | Recipient ID |
| `campaign_id` | Integer | Campaign ID (use with `email_address`) |
| `email_address` | String | Recipient email (use with `campaign_id`) |
