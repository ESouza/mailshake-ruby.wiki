# Pagination

All list endpoints in the Mailshake API use cursor-based pagination.

## How It Works

1. Make an initial request (optionally with `per_page`)
2. If the response includes a `nextToken`, pass it in the next request to fetch the next page
3. Repeat until `nextToken` is `nil`

## Example

List endpoints return a `Models::List` object with `Enumerable` support:

```ruby
campaigns = Mailshake::Campaigns.new
all_campaigns = []

result = campaigns.list(per_page: 25)
all_campaigns.concat(result.results)

while result.next_token
  result = campaigns.list(per_page: 25, next_token: result.next_token)
  all_campaigns.concat(result.results)
end

# Each item is a model object
all_campaigns.first.title  # => "Q2 Outreach"
```

You can also iterate directly:

```ruby
result = campaigns.list
result.each { |campaign| puts campaign.title }
result.map(&:title)
result.select(&:is_paused)
```

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `per_page` | Integer | Number of results per page |
| `next_token` | String | Cursor from a previous response |

## Supported Endpoints

All `list`-type methods support pagination:

- `Campaigns#list`
- `Recipients#list`
- `Activity#sent`, `#opens`, `#clicks`, `#replies`, `#created_leads`, `#lead_assignments`, `#lead_status_changes`
- `Leads#list`
- `Team#list_members`
- `Senders#list`

## Parameter Conversion

Note that the gem automatically converts `next_token` (snake_case) to `nextToken` (camelCase) when sending requests to the API. You always use snake_case in Ruby.
