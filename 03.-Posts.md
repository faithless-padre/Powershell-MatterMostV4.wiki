# Posts

Cmdlets for working with MatterMost messages: sending, retrieving, updating, deleting, and pinning.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Send-MMMessage` | Send a message to a channel by name (convenience wrapper) |
| `New-MMPost` | Create a post with full control (attachments, props, root thread) |
| `Get-MMPost` | Get a single post by ID |
| `Get-MMMessage` | Get a post by ID or search by text in a channel |
| `Get-MMPostThread` | Get a full thread (root post + all replies) |
| `Get-MMChannelPosts` | List posts in a channel with pagination |
| `Set-MMPost` | Edit an existing post |
| `Remove-MMPost` | Delete a post |
| `Add-MMPostPin` | Pin a post to a channel |
| `Remove-MMPostPin` | Unpin a post from a channel |

## Examples

```powershell
# Send a simple message
Send-MMMessage -ChannelName 'town-square' -Message 'Hello everyone!'

# Reply in a thread
$root = Get-MMPost -PostId 'abc123'
New-MMPost -ChannelId $root.channel_id -Message 'This is a reply' -RootId $root.id

# Get the last 10 posts in a channel
Get-MMChannelPosts -ChannelName 'general' -PerPage 10

# Edit a post
Get-MMPost -PostId 'abc123' | Set-MMPost -Message 'Corrected message'

# Delete a post
Get-MMPost -PostId 'abc123' | Remove-MMPost

# Pin an important announcement
Get-MMPost -PostId 'abc123' | Add-MMPostPin

# Get a full thread
Get-MMPostThread -PostId 'abc123'

# Send a message with an attachment
New-MMPost -ChannelId 'ch123' -Message 'See attached' -FileIds 'file456'
```
