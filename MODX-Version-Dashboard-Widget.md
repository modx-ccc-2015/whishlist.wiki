# Update prepare
0. Check for new versions, decide if allowed to automatically upgrade (e.g. update only minor versions) or only inform the administrator
1. Logout and lock
2. Backup
   - Excludes
   - CLI component to restore
   - Restore: logout and lock MODX
   - Transfer backup + check integrity
3. Clear cache
4. Download new version / check / check compatibility
5. Check additional requirements (these check can be nicked from the MODX Setup/Installer)
6. Unzip to location
7. Optional: only check differences between current version and downloaded files

# Actual update

## Success
- Mail
- Restore users
- Inform
- Clean up

## Fail:
- Rollback
- Mail
- Restore
- Inform