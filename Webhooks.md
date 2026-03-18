# Webhooks

Cmdlets for managing MatterMost incoming and outgoing webhooks.

**Incoming webhooks** — external services POST messages into MatterMost channels via a URL.

**Outgoing webhooks** — MatterMost fires a POST to your server when a message matches trigger words.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMIncomingWebhook` | List incoming webhooks, optionally filtered by team |
| `New-MMIncomingWebhook` | Create a new incoming webhook for a channel |
| `Set-MMIncomingWebhook` | Update an existing incoming webhook |
| `Remove-MMIncomingWebhook` | Delete an incoming webhook |
| `Get-MMOutgoingWebhook` | List outgoing webhooks, optionally filtered by team or channel |
| `New-MMOutgoingWebhook` | Create a new outgoing webhook |
| `Set-MMOutgoingWebhook` | Update an existing outgoing webhook |
| `Remove-MMOutgoingWebhook` | Delete an outgoing webhook |
| `Reset-MMOutgoingWebhookToken` | Regenerate the security token for an outgoing webhook |

## Examples

```powershell
# Create an incoming webhook for #alerts
New-MMIncomingWebhook -ChannelName 'alerts' -DisplayName 'Monitoring Alerts'

# List all incoming webhooks for a team
Get-MMIncomingWebhook -TeamName 'dev'

# Remove all webhooks for a team
Get-MMIncomingWebhook -TeamName 'old-project' | Remove-MMIncomingWebhook

# Create an outgoing webhook that triggers on !deploy
New-MMOutgoingWebhook `
    -TeamName 'dev' `
    -DisplayName 'Deploy Hook' `
    -TriggerWords @('!deploy') `
    -CallbackUrls @('https://ci.example.com/mattermost')

# Rotate a webhook token after a security incident
Get-MMOutgoingWebhook -HookId 'hook123' | Reset-MMOutgoingWebhookToken

# Update callback URLs
Get-MMOutgoingWebhook -HookId 'hook123' |
    Set-MMOutgoingWebhook -DisplayName 'Deploy Hook' -CallbackUrls @('https://new-ci.example.com/hook')
```
