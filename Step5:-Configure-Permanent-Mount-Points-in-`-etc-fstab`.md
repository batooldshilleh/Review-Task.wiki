### Step: Configure Permanent Mount Points in `/etc/fstab`

**Task:** Edit `/etc/fstab` to create a permanent mount point for the hard drive `sdb` and to mount a Windows shared directory.

Since we are using Ubuntu, we will follow this method:

#### Steps:

1. **Obtain the UUID of the `sdb` Drive:**
   - We first need to get the UUID (Universally Unique Identifier) of the `sdb` hard drive. We can do this by running:
     ```bash
     sudo blkid /dev/sdb
     ```
   - This command will return information about the `sdb` drive, including its UUID.

2. **Edit the `/etc/fstab` File:**
   - Next, we will add an entry to the `/etc/fstab` file to ensure that `sdb` is mounted automatically at boot.
   - We can open the `/etc/fstab` file using a text editor with root permissions. For example:
     ```bash
     sudo nano /etc/fstab
     ```

3. **Add the Mount Entry:**
   - In the `fstab` file, we will add the following line, replacing `<UUID_OF_SDB>` with the actual UUID obtained from the previous step:
     ```bash
     UUID=<UUID_OF_SDB> /mnt ext4 defaults 0 0
     ```
   - This line ensures that the `sdb` drive is mounted to `/mnt` using the `ext4` file system with default options.

4. **Save the Changes:**
   - After adding the line, we need to save the changes and exit the text editor (in Nano, we can do this by pressing `CTRL + X`, then `Y`, and `Enter`).

5. **Test the Configuration:**
   - To test our configuration without rebooting, we can use the following command:
     ```bash
     sudo mount -a
     ```
   - This command will mount all filesystems mentioned in `/etc/fstab`. We can check if `sdb` is mounted correctly by running:
     ```bash
     df -h
     ```

#### Mounting a Windows Shared Directory
- If we also need to mount a Windows shared directory, we can add another line to `/etc/fstab` similar to this:
  ```bash
  //WINDOWS_SERVER/SHARE /mnt/windows cifs credentials=/path/to/credentials/file,uid=1000,gid=1000 0 0
  ```
- In this line:
  - Replace `//WINDOWS_SERVER/SHARE` with the actual path to the Windows shared directory.
  - Make sure to create a credentials file that contains the username and password for accessing the share.

### Screenshots

1. **Obtain the UUID of the `sdb` Drive:**:

   ```bash
    sudo blkid 
   ```
   ![cd command](https://github.com/user-attachments/assets/8cbc1d51-0272-4f47-bd86-5e1f40c23842)

2. Edit the `/etc/fstab` File:

    ```bash
     sudo nano /etc/fstab
     ```
   ![cd command](https://github.com/user-attachments/assets/29a66fdd-0b47-4bf8-883a-5f8cc7f8235d)

3. **Add the Mount Entry:**

     ```bash
     UUID=<UUID_OF_SDB> /mnt ext4 defaults 0 0
     ```

![Screenshot from 2024-09-21 10-36-03](https://github.com/user-attachments/assets/687c6162-896c-46fd-a2a0-2321dba3d4e6)

4. **Save the Changes:**

![Screenshot from 2024-09-21 10-30-38](https://github.com/user-attachments/assets/7f7eea6a-0229-411d-984c-4ce6ff193ac2)

5. **Test the Configuration:**

    ```bash
     sudo mount -a
     ```

   ```bash
     df -h
     ```

![image](https://github.com/user-attachments/assets/7819629b-9a7c-4c1c-9ee1-f2d79f68600b)


### Notes:
- It's essential to ensure the paths and options are correct to avoid boot issues.
- We should always back up the original `/etc/fstab` file before making changes.

