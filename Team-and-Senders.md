# Team & Senders

## Team Members

List members of your Mailshake team.

Returns a `Models::List` of `User` objects.

```ruby
team = Mailshake::Team.new

members = team.list_members
members.each do |user|
  puts "#{user.full_name} <#{user.email_address}>"
  puts "  admin: #{user.is_team_admin}"
end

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

Returns a `Models::List` of `Sender` objects.

```ruby
senders = Mailshake::Senders.new

list = senders.list
list.each { |s| puts "#{s.from_name} <#{s.email_address}>" }

senders.list(search: "sales")
senders.list(next_token: "abc", per_page: 10)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `search` | String | Filter by name/email |
| `next_token` | String | Pagination cursor |
| `per_page` | Integer | Results per page |
