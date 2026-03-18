# Status

Cmdlets for managing MatterMost user presence and custom status.

**Presence status** — online, away, dnd, offline — controls the indicator dot next to the username.

**Custom status** — emoji + text shown next to the username (e.g. 🏠 Working from home).

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMUserStatus` | Get the current presence status of one or more users |
| `Set-MMUserStatus` | Set presence status: `online`, `away`, `dnd`, `offline` |
| `Set-MMUserCustomStatus` | Set a custom status with emoji, text, and optional expiry |
| `Remove-MMUserCustomStatus` | Clear a user's custom status |

## Examples

```powershell
# Check your own status
Get-MMUser | Get-MMUserStatus

# Set yourself to Do Not Disturb for 2 hours
Get-MMUser | Set-MMUserStatus -Status dnd -DndEndTime (Get-Date).AddHours(2)

# Set a custom status
Set-MMUserCustomStatus -UserId 'abc123' -Emoji 'house' -Text 'Working from home' -Duration 'today'

# Set a custom status until a specific time
Set-MMUserCustomStatus -UserId 'abc123' `
    -Emoji 'calendar' `
    -Text 'In a meeting' `
    -Duration 'date_and_time' `
    -ExpiresAt (Get-Date '15:30')

# Clear custom status
Get-MMUser | Remove-MMUserCustomStatus

# Check statuses of multiple users
Get-MMTeamMembers -TeamName 'dev' |
    ForEach-Object { Get-MMUserStatus -UserId $_.user_id }
```
