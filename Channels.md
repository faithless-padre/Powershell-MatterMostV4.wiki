# Channels

Cmdlets for managing MatterMost channels: creating, updating, archiving, and managing membership.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMChannel` | Get a channel by ID, name, or filter. `-All` for full list |
| `New-MMChannel` | Create a new public or private channel |
| `New-MMDirectChannel` | Open a direct message channel between two users |
| `New-MMGroupChannel` | Open a group message channel for multiple users |
| `Set-MMChannel` | Update channel settings (name, header, purpose, etc.) |
| `Set-MMChannelPrivacy` | Switch a channel between public and private |
| `Remove-MMChannel` | Archive a channel |
| `Restore-MMChannel` | Restore an archived channel |
| `Get-MMChannelMembers` | List all members of a channel |
| `Add-MMUserToChannel` | Add a user to a channel |
| `Remove-MMUserFromChannel` | Remove a user from a channel |
| `Get-MMUserChannels` | List all channels a user belongs to |

## Examples

```powershell
# Get all public channels in the default team
Get-MMChannel -All

# Filter channels by name prefix (client-side)
Get-MMChannel -Filter { $_.name -like 'dev-*' }

# Create a private channel
New-MMChannel -Name 'secret-ops' -DisplayName 'Secret Ops' -Type Private

# Archive a channel
Get-MMChannel -Name 'old-project' | Remove-MMChannel

# Move a user to a different channel
Get-MMUser -Username 'jdoe' | Add-MMUserToChannel -ChannelName 'new-team'

# Get all channels for a user
Get-MMUser -Username 'jdoe' | Get-MMUserChannels

# Make a channel private
Get-MMChannel -Name 'announcements' | Set-MMChannelPrivacy -Privacy Private

# Open a DM between two users
New-MMDirectChannel -UserIds 'user1id', 'user2id'
```
