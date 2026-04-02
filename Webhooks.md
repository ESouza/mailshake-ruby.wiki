# Webhooks (Push)

Set up webhooks to receive real-time notifications when events occur in your Mailshake campaigns.

```ruby
push = Mailshake::Push.new
```

## Create a Webhook

```ruby
push.create(target_url: "https://example.com/webhooks/mailshake", event: "reply")
```

With optional filter:

```ruby
push.create(
  target_url: "https://example.com/webhooks/mailshake",
  event: "reply",
  filter: { campaignID: 42 }
)
```

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `target_url` | String | Yes | URL to receive webhook POST requests |
| `event` | String | Yes | Event type to subscribe to |
| `filter` | Hash | No | Filter which events trigger the webhook |

## Delete a Webhook

```ruby
push.delete(target_url: "https://example.com/webhooks/mailshake")
```
