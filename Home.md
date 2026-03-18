# MatterMostV4

PowerShell module for managing [MatterMost](https://mattermost.com) via its REST API.
Supports Windows PowerShell 5.1 and PowerShell 7+.

## Installation

```powershell
Install-Module MatterMostV4
```

## Quick Start

```powershell
# Connect
Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

# Get current user
Get-MMUser

# Post a message
Send-MMMessage -ChannelName 'town-square' -Message 'Hello from PowerShell!'
```

## Commands

| Category | Cmdlets |
|----------|---------|
| [Users](Users) | Get, create, update, disable, manage sessions and tokens |
| [Channels](Channels) | Get, create, update, manage membership |
| [Teams](Teams) | Get, create, update, manage membership |
| [Posts](Posts) | Send, get, update, delete, pin messages |
| [Bots](Bots) | Get, create, update, enable/disable bots |
| [Webhooks](Webhooks) | Manage incoming and outgoing webhooks |
| [Emoji](Emoji) | List, create, remove custom emoji |
| [Files](Files) | Upload, download, get metadata |
| [Status](Status) | Get and set user presence and custom status |
| [Roles](Roles) | Get and update system roles |
| [Connection](Connection) | Connect and disconnect from the server |

## Source

[github.com/faithless-padre/Powershell-MatterMostV4](https://github.com/faithless-padre/Powershell-MatterMostV4)
