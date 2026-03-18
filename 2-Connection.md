# Connection

Cmdlets for connecting and disconnecting from a MatterMost server.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Connect-MMServer` | Authenticate and store the session for subsequent cmdlets |
| `Disconnect-MMServer` | Log out and clear the stored session |

## Connect-MMServer

Authentication options:

```powershell
# Username/password (interactive prompt)
Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential)

# Username/password (non-interactive)
$cred = [PSCredential]::new('admin', (ConvertTo-SecureString 'pass' -AsPlainText -Force))
Connect-MMServer -Url 'https://mattermost.example.com' -Credential $cred

# Personal Access Token
Connect-MMServer -Url 'https://mattermost.example.com' -Token 'your-token-here'
```

Set a default team (used by cmdlets that need a team but don't require `-TeamId`):

```powershell
Connect-MMServer -Url 'https://mattermost.example.com' -Credential (Get-Credential) -DefaultTeam 'dev'

# Now these work without specifying -TeamId
Get-MMChannel
Add-MMUserToTeam -UserId 'abc123'
```

## Disconnect-MMServer

```powershell
Disconnect-MMServer
```

Revokes the current session token on the server and clears local state.
