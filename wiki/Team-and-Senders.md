# Team & Senders

## Team Members

List members of your Mailshake team.

```ruby
team = Mailshake::Team.new

team.list_members
team.list_members(search: "alice")
team.list_members(next_token: "abc", per_page: 10)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `search` | String | Filter by name/email |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |

## Senders

List sender accounts configured in Mailshake.

```ruby
senders = Mailshake::Senders.new

senders.list
senders.list(search: "sales")
senders.list(next_token: "abc", per_page: 10)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `search` | String | Filter by name/email |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |
