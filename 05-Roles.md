# Roles

Cmdlets for managing MatterMost system roles and their permissions.

Roles define what users can and cannot do at the system level.
Common roles: `system_user`, `system_admin`, `system_guest`, `team_user`, `channel_user`, etc.

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| `Get-MMRole` | Get a role definition by name or ID |
| `Set-MMRole` | Update the permissions for a role |

> To assign roles to a specific user, use `Set-MMUserRole` (see [Users](04-Users)).

## Examples

```powershell
# View the system_user role and its permissions
Get-MMRole -Name 'system_user'

# View all permissions on the channel_user role
Get-MMRole -Name 'channel_user' | Select-Object -ExpandProperty permissions

# Update a role's permissions
$role = Get-MMRole -Name 'system_user'
$perms = $role.permissions + 'create_post'
Set-MMRole -RoleId $role.id -Permissions $perms
```
