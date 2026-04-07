# MatterMostV4

PowerShell module for managing [MatterMost](https://mattermost.com) via its REST API.
Supports Windows PowerShell 5.1 and PowerShell 7+.

## Table of Contents

- [Getting Started](01.-Getting-Started) — installation, connecting, first commands
- [Connection](02.-Connection) — connect and disconnect from the server
- [Posts](03.-Posts) — send, get, edit, delete, pin messages
- [Users](04.-Users) — create, update, disable, manage sessions and tokens
- [Roles](05.-Roles) — system role permissions
- [Status](06.-Status) — presence and custom status
- [Channels](07.-Channels) — create, update, archive, manage membership
- [Teams](08.-Teams) — create, update, archive, manage membership
- [Emoji](09.-Emoji) — list, upload, remove custom emoji
- [Files](10.-Files) — upload, download, get metadata
- [Webhooks](11.-Webhooks) — incoming and outgoing webhooks
- [Bots](12.-Bots) — create, update, enable/disable bot accounts
- [Reactions](13.-Reactions) — add, remove, list emoji reactions on posts
- [Scheduled Posts](14.-Scheduled-Posts) — create and manage scheduled posts (Enterprise/Professional)
- [System](15.-System) — server health, config, logs, audits, caches, license

## Quick Start

```powershell
Install-Module MatterMostV4

Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

Get-MMUser

Send-MMMessage -ChannelName 'town-square' -Message 'Hello from PowerShell!'
```

## Source

[github.com/faithless-padre/Powershell-MatterMostV4](https://github.com/faithless-padre/Powershell-MatterMostV4)
