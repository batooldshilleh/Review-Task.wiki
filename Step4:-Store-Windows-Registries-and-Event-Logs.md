### Step4: Store Windows Registries and Event Logs

**Task:** Transfer all registries and event logs from our Windows system to the hard drive identified as `sdb`.

#### Steps:

1. **Prepare the External Hard Drive:**
   - Ensure that our hard drive (`sdb`) is properly connected to our system and is accessible.

2. **Mount the Hard Drive (if necessary):**
   - If the hard drive is not automatically mounted, we may need to mount it manually. Use the following command to create a mount point:
     ```bash
     sudo mkdir /mnt/sdb
     ```
   - Then mount the drive:
     ```bash
     sudo mount /dev/sdb1 /mnt/sdb
     ```
   - Replace `/dev/sdb1` with the correct partition if necessary.

3. **Export Windows Registries:**
   - On our Windows machine, open the Registry Editor (`regedit`).
   - Select the registry key we want to export.
   - Click on `File` > `Export`.
   - Choose a location on the `sdb` drive to save the exported registry files.

4. **Copy Event Logs:**
   - Open the Event Viewer (`eventvwr`).
   - Navigate to the logs you want to export (e.g., Application, Security, System).
   - Right-click on the log and select `Save All Events As...`.
   - Choose the `sdb` drive as the destination and save the event log files.

5. **Verify the Transfer:**
   - Check the contents of the `sdb` drive to ensure all registries and event logs have been copied successfully:
     ```bash
     ls /mnt/sdb
     ```

#### Notes:
- Ensure that we have the appropriate permissions to access and export registry and event log files on your Windows system.
- Make sure the `sdb` drive has enough space to accommodate all the files.

### References:
- [How to Export Registry Keys](https://support.microsoft.com/en-us/help/322755/how-to-back-up-and-restore-the-registry-in-windows)
- [Using Event Viewer](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-viewer)
