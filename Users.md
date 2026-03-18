# Users

Cmdlets for managing MatterMost users: creating accounts, updating profiles, managing sessions, tokens, and roles.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMUser` | Get a user by ID, username, email, or filter. `-All` for full list |
| `New-MMUser` | Create a new user account |
| `Set-MMUser` | Update user profile fields (name, email, nickname, timezone, etc.) |
| `Remove-MMUser` | Soft-delete (deactivate) a user |
| `Enable-MMUser` | Reactivate a deactivated user |
| `Disable-MMUser` | Deactivate a user without deleting them |
| `Set-MMUserRole` | Assign system roles (`system_user`, `system_admin system_user`) |
| `Set-MMUserPassword` | Change a user's password |
| `ConvertTo-MMGuestUser` | Demote a regular user to guest |
| `ConvertFrom-MMGuestUser` | Promote a guest back to regular user |
| `Get-MMUserSession` | List active sessions for a user |
| `Revoke-MMUserSession` | Terminate a specific session |
| `Revoke-MMAllUserSessions` | Terminate all sessions for a user |
| `Get-MMUserToken` | List personal access tokens for a user |
| `New-MMUserToken` | Create a personal access token |
| `Revoke-MMUserToken` | Revoke a personal access token |
| `Get-MMUserStats` | Get server-wide user counts |
| `Get-MMUserAudit` | Get the audit log for a user |

## Examples

```powershell
# Find a user and update their profile
Get-MMUser -Username 'jdoe' | Set-MMUser -Nickname 'John' -Position 'Developer'

# Create a user and add them to a team
$pass = ConvertTo-SecureString 'Pass123!' -AsPlainText -Force
New-MMUser -Username 'newguy' -Email 'new@example.com' -Password $pass |
    Add-MMUserToTeam -TeamId 'team123'

# Disable all users matching a filter
Get-MMUser -Filter { username -like 'contractor_*' } | Disable-MMUser

# Make a user an admin
Get-MMUser -Username 'jdoe' | Set-MMUserRole -Roles 'system_admin system_user'

# Kick a user off all devices
Get-MMUser -Username 'jdoe' | Revoke-MMAllUserSessions

# Create a bot token and save it
$token = New-MMUserToken -UserId 'abc123' -Description 'CI pipeline'
$token.Token | Set-Content ./ci-token.txt

# Bulk-create users from CSV
Import-Csv users.csv | ForEach-Object {
    $pass = ConvertTo-SecureString $_.Password -AsPlainText -Force
    New-MMUser -Username $_.Username -Email $_.Email -Password $pass
}
```
