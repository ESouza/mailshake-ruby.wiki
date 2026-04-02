# Pagination

All list endpoints in the Mailshake API use cursor-based pagination.

## How It Works

1. Make an initial request (optionally with `per_page`)
2. If the response includes a `nextToken`, pass it in the next request to fetch the next page
3. Repeat until `nextToken` is `nil`

## Example

```ruby
campaigns = Mailshake::Campaigns.new
all_campaigns = []

result = campaigns.list(per_page: 25)
all_campaigns.concat(result["results"])

while result["nextToken"]
  result = campaigns.list(per_page: 25, next_token: result["nextToken"])
  all_campaigns.concat(result["results"])
end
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
