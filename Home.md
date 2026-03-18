# MatterMostV4

PowerShell module for managing [MatterMost](https://mattermost.com) via its REST API.
Supports Windows PowerShell 5.1 and PowerShell 7+.

## Table of Contents

- [Getting Started](Getting-Started) — installation, connecting, first commands
- [Users](Users) — create, update, disable, manage sessions and tokens
- [Channels](Channels) — create, update, archive, manage membership
- [Teams](Teams) — create, update, archive, manage membership
- [Posts](Posts) — send, get, edit, delete, pin messages
- [Bots](Bots) — create, update, enable/disable bot accounts
- [Webhooks](Webhooks) — incoming and outgoing webhooks
- [Emoji](Emoji) — list, upload, remove custom emoji
- [Files](Files) — upload, download, get metadata
- [Status](Status) — presence and custom status
- [Roles](Roles) — system role permissions
- [Connection](Connection) — connect and disconnect from the server

## Quick Start

```powershell
Install-Module MatterMostV4

Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

Get-MMUser

Send-MMMessage -ChannelName 'town-square' -Message 'Hello from PowerShell!'
```

## Source

[github.com/faithless-padre/Powershell-MatterMostV4](https://github.com/faithless-padre/Powershell-MatterMostV4)
