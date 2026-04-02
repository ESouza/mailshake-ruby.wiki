# Campaigns

Manage your Mailshake email outreach campaigns.

```ruby
campaigns = Mailshake::Campaigns.new
```

## Return Types

| Method | Returns |
|--------|---------|
| `list` | `Models::List` of `Campaign` |
| `get` | `Models::Campaign` |
| `create` | `Models::Campaign` |
| `pause` | Hash |
| `unpause` | Hash |
| `export` | `Models::CampaignExportRequest` |
| `export_status` | `Models::CampaignExport` |

## List Campaigns

```ruby
list = campaigns.list
list.each { |c| puts c.title }
list.next_token  # pagination cursor

campaigns.list(search: "onboarding")
campaigns.list(next_token: "abc", per_page: 25)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `search` | String | Filter campaigns by title |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |

## Get a Campaign

```ruby
campaign = campaigns.get(campaign_id: 42)
campaign.title                    # => "Q2 Outreach"
campaign.is_paused                # => false
campaign.sender.email_address     # => "sales@company.com"
campaign.messages.first.subject   # => "Hey {{first}}"
```

## Create a Campaign

```ruby
campaigns.create(title: "Q2 Outreach")
campaigns.create(title: "Q2 Outreach", sender_id: 7)
```

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `title` | String | Yes | Campaign title |
| `sender_id` | Integer | No | ID of the sender to use |

## Pause / Unpause

```ruby
campaigns.pause(campaign_id: 42)
campaigns.unpause(campaign_id: 42)
```

## Export

Exporting is asynchronous. First request the export, then poll for status:

```ruby
# Start export
result = campaigns.export(campaign_ids: [42, 43], export_type: "csv", timezone: "US/Eastern")
status_id = result.check_status_id

# Check status
status = campaigns.export_status(status_id: status_id)
if status.is_finished
  puts status.csv_download_url
end
```

**Export Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `campaign_ids` | Array | Campaign IDs to export |
| `export_type` | String | Export format |
| `timezone` | String | Timezone for date formatting |
