### Task Overview: Ubuntu Forensics Setup

In this hands-on task, we will prepare an Ubuntu 24 environment tailored for digital forensics. The following specifications and steps are required to set up our system and conduct various forensic analyses.

#### Specifications:
- **Operating System**: Ubuntu 24
- **RAM**: 4GB
- **Hard Disk**: Customize according to available size
- **Additional Storage**: Add a second hard drive (sdb) with a size of 5GB.

#### Steps to Complete the Task:
1. **Install Ubuntu**:
   - Perform a manual installation.
   - Create partitions: `/`, `/boot`, `/home`, and swap, based on the hard disk size.

2. **System Configuration**:
   - Apply all necessary updates and upgrades to ensure the system is ready for forensic examinations.
   - Create a main directory named `Forensics_Projects` in your home directory.

3. **Data Preparation**:
   - Transfer all Windows registries and event logs to the `sdb` hard drive.
   - Edit `/etc/fstab` to establish permanent mount points for both the `sdb` hard drive and the shared Windows directory, utilizing `blkid`.

4. **Registry and Log Parsing**:
   - Use **RegRipper** to parse Windows registries.
   - Run `evtx_dum.py` (Python script) to extract event logs.
   - Utilize the Prefetch Parser from Eric Zimmerman to analyze the Prefetch folder.

5. **Image Creation**:
   - In the `Forensics_Projects` directory, create an image of the `sdb` drive using the following tools:
     - **Ewfacquire** to generate an `.e01` image.
     - **Dcfldd** to create two split `.dd` images.

6. **Analysis Commands**:
   - Execute Sleuth Kit commands on the created images:
     - `mmls`, `mmstat`, `img_stat`, `fstat`, `fls`, `ils`, `icat`, `tsk_recover`, `blkls`, `blkstat`.
   - Compute and verify MD5 and SHA1 hashes to ensure the original and working copy images match.
   - Attempt data carving on the images using **Scalpel** and **Foremost**.

7. **Wine Installation**:
   - Install **Wine** on Ubuntu to enable the use of **Registry Explorer** (Eric Zimmerman).

