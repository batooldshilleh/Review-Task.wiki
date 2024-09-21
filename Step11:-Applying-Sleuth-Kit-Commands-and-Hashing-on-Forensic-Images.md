### Step 11: Applying Sleuth Kit Commands and Hashing on Forensic Images

**Objective:** In this step, we will apply a series of Sleuth Kit commands on two forensic images to analyze them, verify their integrity using hashing algorithms, and attempt to carve data from them using tools like `scalpel` and `foremost`.

#### Steps:

#### 1. **Use Sleuth Kit Commands:**

##### **1.1 mmls (Partition Layout):**
- `mmls` displays the partition layout of a disk image. This helps us understand the structure of the image and locate partitions.
  ```bash
  mmls sda_image.dd
  ```
  - Output: Partition details such as start, end sectors, and type of partition.

##### **1.2 mmstat (File System Status):**
- `mmstat` shows the status of the media management header, providing information about the file system.
  ```bash
  mmstat sda_image.dd
  ```

##### **1.3 img_stat (Image Details):**
- `img_stat` provides detailed information about the forensic image itself.
  ```bash
  img_stat sda_image.dd
  ```

##### **1.4 fstat (File Status):**
- `fstat` shows detailed file information, similar to `stat` in Linux.
  ```bash
  fstat -o 63 sda_image.dd
  ```

##### **1.5 fls (File and Directory Listing):**
- `fls` lists files and directories within a forensic image.
  ```bash
  fls -o 63 -f ntfs sda_image.dd
  ```

##### **1.6 ils (Inode Listing):**
- `ils` lists all the inodes, representing files and directories.
  ```bash
  ils -o 63 -f ntfs sda_image.dd 
  ```

##### **1.7 icat (Extract File by Inode):**
- `icat` extracts a file from the image using its inode number.
  ```bash
  icat -o 63 -f ntfs sda_image.dd 32
  ```

##### **1.8 tsk_recover (Recover Deleted Files):**
- `tsk_recover` recovers deleted files from a forensic image.
  ```bash
  tsk_recover -o 63 sda_image.dd  recover
  ```

##### **1.9 blkls (Extract Unallocated Space):**
- `blkls` extracts unallocated space from the forensic image.
  ```bash
  blkls -o 36 sda_image.dd
  ```

##### **1.10 blkstat (Block Status Information):**
- `blkstat` displays detailed information about a specific block within the forensic image.
  ```bash
  blkstat -o 63 -f ntfs sda_image.dd 32
  ```

#### 2. **Hashing the Images:**
- To ensure forensic integrity, calculate `MD5` and `SHA1` hashes of both original and working images.

##### **MD5 Hash:**
  ```bash
  md5sum forensics_sda1.e01.E01
  md5sum sda_image.dd
  ```

##### **SHA1 Hash:**
  ```bash
  sha1sum forensics_sda1.e01.E01
  sha1sum sda_image.dd
  ```

- Compare hashes to confirm integrity.

#### 3. **Carving the Images Using Scalpel and Foremost:**

##### **3.1 Using Scalpel:**
  ```bash
  scalpel -c /etc/scalpel/scalpel.conf sda_image.dd -o scalout
  ```

##### **3.2 Using Foremost:**
  ```bash
  foremost -i sda_image.dd
  foremost -t docs -i sda_image.dd -o out
  ```

### Screenshots
1. **mmls**: 

![Screenshot from 2024-09-21 17-58-42](https://github.com/user-attachments/assets/74c73d65-85c4-49fb-9422-0c1a04abdca7)

2.**img_stat**:

![Screenshot from 2024-09-21 17-58-42](https://github.com/user-attachments/assets/7373f80b-9307-4c8d-a130-ce8a58a49f9c)

3.**mmstat** :

![Screenshot from 2024-09-21 17-58-42](https://github.com/user-attachments/assets/d5dd38ad-1da7-48d7-a6ae-8088296be0cf)


### Notes:
- Here you will find a guide for using [Sleuth Kit](https://github.com/batooldshilleh/SleuthKit-Ubuntu) [and](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-7:-Sleuth-Kit).
- Hashing and carving guide can be found [here](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-8:-Hashing-and-Carving).