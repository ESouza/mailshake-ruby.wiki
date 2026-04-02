# Activity Tracking

Track email engagement across your campaigns.

```ruby
activity = Mailshake::Activity.new
```

## Return Types

| Method | Returns |
|--------|---------|
| `sent` | `Models::List` of `SentMessage` |
| `opens` | `Models::List` of `Open` |
| `clicks` | `Models::List` of `Click` |
| `replies` | `Models::List` of `Reply` |
| `created_leads` | `Models::List` of `Lead` |
| `lead_assignments` | `Models::List` of `Lead` |
| `lead_status_changes` | `Models::List` of `LeadStatus` |

## Sent Messages

```ruby
sent = activity.sent
sent.each do |msg|
  puts "#{msg.subject} -> #{msg.recipient.email_address}"
  puts msg.plain_text_body
end

activity.sent(campaign_id: 42)
activity.sent(
  campaign_id: 42,
  message_type: "initial",
  campaign_message_type: "initial",
  recipient_email_address: "alice@example.com",
  exclude_body: true
)
```

## Opens

```ruby
opens = activity.opens
opens.each do |open|
  puts "#{open.recipient.email_address} opened at #{open.action_date}"
  puts "  duplicate: #{open.is_duplicate}"
end

activity.opens(campaign_id: 42, exclude_duplicates: true)
activity.opens(since: "2026-01-01")
```

## Clicks

```ruby
clicks = activity.clicks
clicks.each { |c| puts "#{c.recipient.email_address} clicked #{c.link}" }

activity.clicks(campaign_id: 42, match_url: "https://example.com")
activity.clicks(exclude_duplicates: true, since: "2026-01-01")
```

## Replies

```ruby
replies = activity.replies
replies.each do |reply|
  puts "#{reply.recipient.email_address} (#{reply.type}): #{reply.subject}"
end

activity.replies(campaign_id: 42, reply_type: "positive")
activity.replies(recipient_email_address: "alice@example.com")
```

## Created Leads

```ruby
activity.created_leads
activity.created_leads(campaign_id: 42)
activity.created_leads(assigned_to_email_address: "rep@company.com", since: "2026-01-01")
```

## Lead Assignments

```ruby
activity.lead_assignments
activity.lead_assignments(campaign_id: 42, since: "2026-01-01")
```

## Lead Status Changes

```ruby
activity.lead_status_changes
activity.lead_status_changes(
  campaign_id: 42,
  recipient_email_address: "alice@example.com",
  assigned_to_email_address: "rep@company.com"
)
```

## Common Parameters

All activity methods support pagination:

| Name | Type | Description |
|------|------|-------------|
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |

Many also support filtering by:

| Name | Type | Description |
|------|------|-------------|
| `campaign_id` | Integer | Filter by campaign |
| `recipient_email_address` | String | Filter by recipient |
| `since` | String | Filter events after this date |
| `exclude_duplicates` | Boolean | Remove duplicate events |
