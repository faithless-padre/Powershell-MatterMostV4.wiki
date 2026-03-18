# Teams

Cmdlets for managing MatterMost teams: creating, updating, archiving, and managing membership.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMTeam` | Get a team by ID, name, or filter. `-All` for full list |
| `New-MMTeam` | Create a new team |
| `Set-MMTeam` | Update team settings (name, description, invite settings, etc.) |
| `Set-MMTeamPrivacy` | Switch a team between Open and Invite-only |
| `Remove-MMTeam` | Archive a team |
| `Restore-MMTeam` | Restore an archived team |
| `Get-MMTeamMembers` | List all members of a team |
| `Get-MMUserTeams` | List all teams a user belongs to |
| `Add-MMUserToTeam` | Add a user to a team |
| `Remove-MMUserFromTeam` | Remove a user from a team |
| `Send-MMTeamInvite` | Send email invitations to join a team |

## Examples

```powershell
# List all teams
Get-MMTeam -All

# Create an invite-only team
New-MMTeam -Name 'backend' -DisplayName 'Backend Team' -Type Invite

# Add a user to a team
Get-MMUser -Username 'jdoe' | Add-MMUserToTeam -TeamId 'team123'

# Get all teams for a user
Get-MMUser -Username 'jdoe' | Get-MMUserTeams

# Send invites to multiple people
Send-MMTeamInvite -TeamName 'dev' -Emails 'alice@example.com', 'bob@example.com'

# Archive a team with confirmation
Get-MMTeam -Name 'old-project' | Remove-MMTeam -Confirm

# Restore an archived team
Get-MMTeam -Name 'old-project' | Restore-MMTeam

# Make a team invite-only
Get-MMTeam -Name 'internal' | Set-MMTeamPrivacy -Privacy Invite

# List all members of a team
Get-MMTeamMembers -TeamName 'dev'
```
