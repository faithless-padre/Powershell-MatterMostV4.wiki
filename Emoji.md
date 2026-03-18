# Emoji

Cmdlets for managing MatterMost custom emoji.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMEmoji` | List all custom emoji, or get one by ID or name |
| `Find-MMEmoji` | Search custom emoji by keyword |
| `New-MMEmoji` | Upload a new custom emoji from an image file |
| `Remove-MMEmoji` | Delete a custom emoji |
| `Save-MMEmojiImage` | Download a custom emoji image to disk |

## Examples

```powershell
# List all custom emoji
Get-MMEmoji

# Find emoji by name
Find-MMEmoji -Term 'deploy'

# Get a specific emoji
Get-MMEmoji -Name 'party-blob'

# Upload a new emoji
New-MMEmoji -Name 'blob-dance' -ImagePath './blob-dance.png'

# Delete an emoji
Get-MMEmoji -Name 'old-emoji' | Remove-MMEmoji

# Download all custom emoji images
Get-MMEmoji | Save-MMEmojiImage -Path './emoji-backup'
```
