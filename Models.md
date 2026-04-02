# Models

All API responses are wrapped in Ruby model objects with snake_case accessors. Models live under the `Mailshake::Models` namespace.

## Overview

| Model | Class | Nested Models |
|-------|-------|---------------|
| User | `Models::User` | -- |
| Campaign | `Models::Campaign` | `sender` (Sender), `messages` (Message[]) |
| Message | `Models::Message` | -- |
| Sender | `Models::Sender` | -- |
| Recipient | `Models::Recipient` | -- |
| Lead | `Models::Lead` | `recipient` (Recipient), `campaign` (Campaign), `assigned_to` (User) |
| SentMessage | `Models::SentMessage` | `recipient` (Recipient), `campaign` (Campaign), `message` (Message) |
| Open | `Models::Open` | `recipient` (Recipient), `campaign` (Campaign), `parent` (SentMessage) |
| Click | `Models::Click` | `recipient` (Recipient), `campaign` (Campaign), `parent` (SentMessage) |
| Reply | `Models::Reply` | `recipient` (Recipient), `campaign` (Campaign), `parent` (SentMessage) |
| LeadStatus | `Models::LeadStatus` | -- |
| CreatedLeads | `Models::CreatedLeads` | -- |
| AddRecipientsRequest | `Models::AddRecipientsRequest` | -- |
| AddedRecipients | `Models::AddedRecipients` | -- |
| CampaignExportRequest | `Models::CampaignExportRequest` | -- |
| CampaignExport | `Models::CampaignExport` | -- |

## Usage

API responses automatically convert camelCase JSON keys to snake_case Ruby methods:

```ruby
campaign = campaigns.get(campaign_id: 42)
campaign.title              # => "Q2 Outreach"
campaign.is_paused          # => false
campaign.created            # => "2026-01-15T10:30:00Z"
```

Nested models are automatically hydrated:

```ruby
campaign.sender              # => Mailshake::Models::Sender
campaign.sender.email_address # => "sales@company.com"
campaign.sender.from_name    # => "Sales Team"

campaign.messages            # => [Mailshake::Models::Message, ...]
campaign.messages.first.type # => "initial"
```

## List Responses

List endpoints return a `Models::List` object that includes `Enumerable`:

```ruby
list = campaigns.list

# Iterate directly
list.each { |campaign| puts campaign.title }

# Use Enumerable methods
list.map(&:title)
list.select(&:is_paused)
list.count

# Access pagination cursor
list.next_token  # => "abc123" or nil
```

## Backwards Compatibility

All models support hash-style access via `[]` using the original camelCase keys:

```ruby
campaign = campaigns.get(campaign_id: 42)

# New style (recommended)
campaign.title
campaign.is_paused

# Old style (still works)
campaign["title"]
campaign["isPaused"]
```

You can also convert any model back to its original hash:

```ruby
campaign.to_h  # => {"id" => 42, "title" => "Q2 Outreach", ...}
```

## Model Reference

### User

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `team_id` | Integer | Associated team ID |
| `team_name` | String | Team name |
| `is_team_admin` | Boolean | Admin status |
| `is_disabled` | Boolean | Account status |
| `email_address` | String | User email |
| `full_name` | String | Complete name |
| `first` | String | First name |
| `last` | String | Last name |
| `team_blocked_date` | String/nil | Compliance block date |

### Campaign

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `title` | String | Campaign name |
| `created` | String | ISO timestamp |
| `is_archived` | Boolean | Archive status |
| `is_paused` | Boolean | Pause status |
| `messages` | Message[] | Message sequence |
| `sender` | Sender | Sender details |
| `url` | String | Mailshake UI link |

### Message

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `type` | String | `"initial"`, `"follow-up"`, `"drip"`, `"on-click"` |
| `subject` | String | Email subject |
| `reply_to_id` | Integer/nil | Parent message for thread |
| `is_paused` | Boolean | Pause status |

### Sender

| Field | Type | Description |
|-------|------|-------------|
| `id` | String | Unique identifier |
| `email_address` | String | From address |
| `from_name` | String | Display name |
| `created` | String | ISO timestamp |

### Recipient

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `email_address` | String | Email address |
| `full_name` | String | Complete name |
| `first` | String | First name |
| `last` | String | Last name |
| `created` | String | ISO timestamp |
| `is_paused` | Boolean | Sending status |
| `contact_id` | Integer | External contact reference |
| `fields` | Hash | Custom data key-value pairs |

### Lead

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `created` | String | ISO timestamp |
| `opened_date` | String | First open time |
| `last_status_change_date` | String/nil | Last status update |
| `contact_id` | Integer | External reference |
| `assigned_on_date` | String | Assignment timestamp |
| `recipient` | Recipient | Embedded recipient |
| `campaign` | Campaign | Embedded campaign |
| `status` | String | `"open"`, `"ignored"`, `"closed"`, `"lost"` |
| `assigned_to` | User | Assigned user |

### SentMessage

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `action_date` | String | ISO timestamp |
| `recipient` | Recipient | Embedded recipient |
| `campaign` | Campaign | Embedded campaign |
| `type` | String | `"campaign-message"` or `"one-off"` |
| `message` | Message | Embedded message |
| `from` | Hash | Email address object |
| `to` | Array | Email address objects |
| `subject` | String | Email subject |
| `external_id` | String | Mail provider ID |
| `external_raw_message_id` | String | Message header ID |
| `external_conversation_id` | String | Thread ID |
| `raw_body` | String | HTML with tracking |
| `body` | String | HTML cleaned |
| `plain_text_body` | String | Text version |

### Open

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `action_date` | String | ISO timestamp |
| `is_duplicate` | Boolean | Repeat open flag |
| `contact_id` | Integer | External reference |
| `recipient` | Recipient | Embedded recipient |
| `campaign` | Campaign | Embedded campaign |
| `parent` | SentMessage | Original sent message |

### Click

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `link` | String | Full URL clicked |
| `action_date` | String | ISO timestamp |
| `is_duplicate` | Boolean | Repeat click flag |
| `contact_id` | Integer | External reference |
| `recipient` | Recipient | Embedded recipient |
| `campaign` | Campaign | Embedded campaign |
| `parent` | SentMessage | Original sent message |

### Reply

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique identifier |
| `action_date` | String | ISO timestamp |
| `recipient` | Recipient | Embedded recipient |
| `campaign` | Campaign | Embedded campaign |
| `type` | String | `"reply"`, `"bounce"`, `"out-of-office"`, `"unsubscribe"`, `"delay-notification"` |
| `parent` | SentMessage | Original sent message |
| `subject` | String | Reply subject |
| `external_id` | String | Mail provider ID |
| `external_raw_message_id` | String | Message header ID |
| `external_conversation_id` | String | Thread ID |
| `raw_body` | String | HTML with tracking |
| `body` | String | HTML cleaned |
| `plain_text_body` | String | Text version |
| `contact_id` | Integer | External reference |

### LeadStatus

| Field | Type | Description |
|-------|------|-------------|
| `status` | String | New status value |
| `lead_id` | Integer | Lead identifier |

### CreatedLeads

| Field | Type | Description |
|-------|------|-------------|
| `leads` | Array | Objects with `recipientID` and `leadID` |
| `emails_not_found` | Array | Unmatched email addresses |
| `invalid_emails` | Array | Validation failures |
| `recipient_ids_not_found` | Array | Missing IDs |
| `is_empty` | Boolean | No conversions flag |

### AddRecipientsRequest

| Field | Type | Description |
|-------|------|-------------|
| `invalid_emails` | Array | Validation failures |
| `is_empty` | Boolean | No imports flag |
| `check_status_id` | Integer | Status tracking ID |

### AddedRecipients

| Field | Type | Description |
|-------|------|-------------|
| `is_finished` | Boolean | Completion flag |
| `problems` | Hash | Contains `unsubscribedEmails`, `alreadyInCampaignEmails`, etc. |

### CampaignExportRequest

| Field | Type | Description |
|-------|------|-------------|
| `is_empty` | Boolean | No exports flag |
| `check_status_id` | Integer | Status tracking ID |

### CampaignExport

| Field | Type | Description |
|-------|------|-------------|
| `is_finished` | Boolean | Completion flag |
| `csv_download_url` | String | Download link when ready |
