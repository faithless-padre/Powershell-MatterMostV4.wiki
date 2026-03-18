# MatterMostV4

PowerShell module for managing [MatterMost](https://mattermost.com) via its REST API.
Supports Windows PowerShell 5.1 and PowerShell 7+.

## Table of Contents

- [Getting Started](1-Getting-Started) — installation, connecting, first commands
- [Connection](2-Connection) — connect and disconnect from the server
- [Posts](3-Posts) — send, get, edit, delete, pin messages
- [Users](4-Users) — create, update, disable, manage sessions and tokens
- [Roles](5-Roles) — system role permissions
- [Status](6-Status) — presence and custom status
- [Channels](7-Channels) — create, update, archive, manage membership
- [Teams](8-Teams) — create, update, archive, manage membership
- [Emoji](9-Emoji) — list, upload, remove custom emoji
- [Files](10-Files) — upload, download, get metadata
- [Webhooks](11-Webhooks) — incoming and outgoing webhooks
- [Bots](12-Bots) — create, update, enable/disable bot accounts

## Quick Start

```powershell
Install-Module MatterMostV4

Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

Get-MMUser

Send-MMMessage -ChannelName 'town-square' -Message 'Hello from PowerShell!'
```

## Source

[github.com/faithless-padre/Powershell-MatterMostV4](https://github.com/faithless-padre/Powershell-MatterMostV4)
