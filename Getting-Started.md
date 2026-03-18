# Getting Started

## Requirements

- Windows PowerShell 5.1 or PowerShell 7+
- MatterMost server with API access
- Account with sufficient permissions for the operations you need

## Installation

```powershell
# From PowerShell Gallery
Install-Module MatterMostV4

# Verify
Get-Module MatterMostV4 -ListAvailable
```

## Connecting

```powershell
# Interactive (prompts for username/password)
Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

# With a Personal Access Token
$token = 'your-token-here'
Connect-MMServer -Url 'https://mattermost.example.com' -Token $token

# Set a default team (used by cmdlets that need a team context)
Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential) -DefaultTeam 'my-team'
```

## First Commands

```powershell
# Who am I?
Get-MMUser

# List all users
Get-MMUser -All

# Get a specific user
Get-MMUser -Username 'jdoe'

# List channels in the default team
Get-MMChannel

# Post a message
Send-MMMessage -ChannelName 'town-square' -Message 'Hello!'
```

## Pipeline

Most cmdlets support pipeline input, which enables compact one-liners:

```powershell
# Add a user to a team
Get-MMUser -Username 'jdoe' | Add-MMUserToTeam -TeamId 'abc123'

# Disable all guest users
Get-MMUser -Filter { roles -like '*guest*' } | Disable-MMUser

# Revoke all sessions for a user
Get-MMUser -Username 'jdoe' | Revoke-MMAllUserSessions

# Get all channels a user belongs to
Get-MMUser -Username 'jdoe' | Get-MMUserChannels

# Send invite to a team via team name
Get-MMTeam -Name 'dev' | Send-MMTeamInvite -Emails 'newguy@example.com'
```

## Disconnecting

```powershell
Disconnect-MMServer
```

## Return Types

Cmdlets that return objects use custom typed classes, which enables pipeline chaining and formatted table output.
Use `Get-Member` on any result to inspect available properties.

| Type | Returned by |
|------|-------------|
| `MMUser` | `Get-MMUser`, `New-MMUser`, `Set-MMUser`, `Enable-MMUser`, `Disable-MMUser`, ... |
| `MMChannel` | `Get-MMChannel`, `New-MMChannel`, `Set-MMChannel`, `Restore-MMChannel`, ... |
| `MMTeam` | `Get-MMTeam`, `New-MMTeam`, `Set-MMTeam`, `Restore-MMTeam`, ... |
| `MMPost` | `Get-MMPost`, `New-MMPost`, `Set-MMPost`, `Get-MMChannelPosts`, ... |
| `MMBot` | `Get-MMBot`, `New-MMBot`, `Set-MMBot`, `Enable-MMBot`, `Disable-MMBot` |
| `MMEmoji` | `Get-MMEmoji`, `Find-MMEmoji`, `New-MMEmoji` |
| `MMFile` | `Send-MMFile`, `Get-MMFileMetadata` |
| `MMIncomingWebhook` | `Get-MMIncomingWebhook`, `New-MMIncomingWebhook`, `Set-MMIncomingWebhook` |
| `MMOutgoingWebhook` | `Get-MMOutgoingWebhook`, `New-MMOutgoingWebhook`, `Set-MMOutgoingWebhook` |
| `MMTeamMember` | `Get-MMTeamMembers` |
| `MMChannelMember` | `Get-MMChannelMembers` |
| `MMSession` | `Get-MMUserSession` |
| `MMUserStatus` | `Get-MMUserStatus`, `Set-MMUserStatus` |
| `MMUserToken` | `Get-MMUserToken`, `New-MMUserToken` |
| `MMRole` | `Get-MMRole`, `Set-MMRole` |

```powershell
# Example: inspect properties of MMUser
Get-MMUser | Get-Member

# Use a property in a pipeline
Get-MMUser -All | Where-Object { $_.delete_at -gt 0 } | Enable-MMUser
```
