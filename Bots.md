# Bots

Cmdlets for managing MatterMost bot accounts.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMBot` | Get bots. Supports `-Filter`, `-IncludeDeleted`, `-OnlyOrphaned` |
| `New-MMBot` | Create a new bot account |
| `Set-MMBot` | Update bot settings (display name, description, icon) |
| `Set-MMBotOwner` | Transfer bot ownership to another user |
| `Enable-MMBot` | Reactivate a disabled bot |
| `Disable-MMBot` | Deactivate a bot |

## Examples

```powershell
# List all active bots
Get-MMBot

# List all bots including deleted
Get-MMBot -IncludeDeleted

# Find bots by display name
Get-MMBot -Filter { $_.display_name -like '*deploy*' }

# Create a bot
New-MMBot -Username 'ci-bot' -DisplayName 'CI Bot' -Description 'Continuous integration notifications'

# Update bot description
Get-MMBot -Filter { $_.username -eq 'ci-bot' } | Set-MMBot -Description 'Updated description'

# Transfer ownership
Get-MMBot -Filter { $_.username -eq 'ci-bot' } | Set-MMBotOwner -UserId 'newowner123'

# Disable a bot
Get-MMBot -Filter { $_.username -eq 'old-bot' } | Disable-MMBot

# Re-enable a bot
Get-MMBot -IncludeDeleted -Filter { $_.username -eq 'old-bot' } | Enable-MMBot
```
