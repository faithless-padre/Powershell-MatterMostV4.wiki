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
