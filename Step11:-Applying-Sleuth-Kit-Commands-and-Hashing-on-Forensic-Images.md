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
  tsk_recover -o 63 sda_image.dd recover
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

2. **img_stat**:

![Screenshot from 2024-09-21 17-58-42](https://github.com/user-attachments/assets/7373f80b-9307-4c8d-a130-ce8a58a49f9c)

3. **mmstat**:

![Screenshot from 2024-09-21 17-58-42](https://github.com/user-attachments/assets/d5dd38ad-1da7-48d7-a6ae-8088296be0cf)

4. **fsstat**:

![Screenshot from 2024-09-21 18-07-59](https://github.com/user-attachments/assets/4975fbc8-400a-4bde-a039-406079a90a74)

5. **ils**:

![Screenshot from 2024-09-21 18-09-46](https://github.com/user-attachments/assets/edd2008b-ce31-43a1-acdc-9077109d4000)

6. **icat**:

![Screenshot from 2024-09-21 18-17-19](https://github.com/user-attachments/assets/fcb116fa-73db-4a2a-bf11-e041eb314139)

7. **tsk_recover**:

![Screenshot from 2024-09-21 18-18-17](https://github.com/user-attachments/assets/ff7d2025-7ba2-40c7-92fe-232e90b48eb3)

8. **blkls**:

![Screenshot from 2024-09-21 18-20-43](https://github.com/user-attachments/assets/554745d9-6fe5-4662-a0b3-803e0cdaa7d3)

9. **blkstat**:

![Screenshot from 2024-09-21 18-20-43](https://github.com/user-attachments/assets/47a3673a-4d07-4d69-8f1a-2d15ff45f2fb)

10. **md5**:
 
* sdda:
![Screenshot from 2024-09-21 18-24-42](https://github.com/user-attachments/assets/22c4ee89-0289-46d2-8346-77633e63d098)

* e0:
![Screenshot from 2024-09-21 18-24-45](https://github.com/user-attachments/assets/27b07036-055f-455c-b0db-d2de809783f8)

11. **sha1**:

* sdda:

![Screenshot from 2024-09-21 18-24-42](https://github.com/user-attachments/assets/22c4ee89-0289-46d2-8346-77633e63d098)

* e0:
![Screenshot from 2024-09-21 18-24-45](https://github.com/user-attachments/assets/27b07036-055f-455c-b0db-d2de809783f8)

12. **scalpel**:

![Screenshot from 2024-09-21 18-30-34](https://github.com/user-attachments/assets/3b207623-4bb8-45d0-b13f-42023989b7a3)

13. **foremost**:

![Screenshot from 2024-09-21 18-28-44](https://github.com/user-attachments/assets/c764ff36-f271-48c5-b95e-e9795066f0bf)

![Screenshot from 2024-09-21 18-29-18](https://github.com/user-attachments/assets/8925ebe1-927d-4c95-bbc9-ae12a5b21d4a)

### Notes:
- **Why are some commands not working correctly, and there's also an issue with the hash not matching?  
This is because the hard disk has some problems; the image is unstable. I had to create an image from an old flash drive, which also seems to be corrupted.**

- Here you will find a guide for using [Sleuth Kit](https://github.com/batooldshilleh/SleuthKit-Ubuntu) and [this link](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-7:-Sleuth-Kit).

- Hashing and carving guide can be found [here](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-8:-Hashing-and-Carving).