# Files

Cmdlets for uploading and downloading files in MatterMost.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Send-MMFile` | Upload a file to a channel (returns file ID for use in posts) |
| `Save-MMFile` | Download a file by ID to disk |
| `Get-MMFileMetadata` | Get metadata for an uploaded file (name, size, MIME type) |
| `Get-MMFileLink` | Get a public download link for a file |

## Examples

```powershell
# Upload a file and attach it to a post
$file = Send-MMFile -ChannelId 'ch123' -FilePath './report.pdf'
New-MMPost -ChannelId 'ch123' -Message 'Here is the report' -FileIds $file.id

# Download a file
Save-MMFile -FileId 'file123' -Path './downloads'

# Get file metadata
Get-MMFileMetadata -FileId 'file123'

# Get a public link for sharing
Get-MMFileLink -FileId 'file123'

# Upload multiple files and post them together
$files = './image1.png', './image2.png' | ForEach-Object {
    Send-MMFile -ChannelId 'ch123' -FilePath $_
}
New-MMPost -ChannelId 'ch123' -Message 'Screenshots' -FileIds ($files.id)
```
