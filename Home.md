# MatterMostV4

PowerShell module for managing [MatterMost](https://mattermost.com) via its REST API.
Supports Windows PowerShell 5.1 and PowerShell 7+.

## Table of Contents

- [Getting Started](Getting-Started) — installation, connecting, first commands
- [Connection](Connection) — connect and disconnect from the server
- [Posts](Posts) — send, get, edit, delete, pin messages
- [Users](Users) — create, update, disable, manage sessions and tokens
- [Roles](Roles) — system role permissions
- [Status](Status) — presence and custom status
- [Channels](Channels) — create, update, archive, manage membership
- [Teams](Teams) — create, update, archive, manage membership
- [Emoji](Emoji) — list, upload, remove custom emoji
- [Files](Files) — upload, download, get metadata
- [Webhooks](Webhooks) — incoming and outgoing webhooks
- [Bots](Bots) — create, update, enable/disable bot accounts

## Quick Start

```powershell
Install-Module MatterMostV4

Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

Get-MMUser

Send-MMMessage -ChannelName 'town-square' -Message 'Hello from PowerShell!'
```

## Source

[github.com/faithless-padre/Powershell-MatterMostV4](https://github.com/faithless-padre/Powershell-MatterMostV4)
