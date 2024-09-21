### Step4.4: Use Ready-Made Files for Registries and Event Logs

**Task:** Instead of exporting registries and event logs from Windows, we will use ready-made files provided by our engineer, which we have transferred to the `/mnt` directory.

#### Steps:

1. **Prepare the Ready-Made Files:**
   - We should ensure that we have the ready-made registry and event log files from the engineer.

2. **Transfer Files to `/mnt`:**
   - We can copy the ready-made files to the `/mnt` directory where our hard drive (`sdb`) is mounted.

#### Using the `cp` Command

The `cp` command is used for copying files and directories in Linux. Here’s a brief overview:

**Basic Syntax:**
```bash
cp [options] source destination
```

**Common Options:**
- `-r`: This option allows us to recursively copy directories and their contents.
- `-i`: This option prompts us before overwriting any existing files.
- `-v`: This option provides verbose output, showing us the files being copied.

**Examples:**
- To copy a single file, we can use:
  ```bash
  cp /path/to/source/file.txt /mnt/destination/
  ```

- To copy a directory and all its contents, we would use:
  ```bash
  cp -r /path/to/source/directory /mnt/destination/
  ```

- To copy with confirmation before overwriting, we would write:
  ```bash
  cp -i /path/to/source/file.txt /mnt/destination/
  ```

### Screenshots

  ![cd command](https://github.com/user-attachments/assets/eba50f01-f674-44be-a9b3-ab933eaa7a4b)

#### Notes:
- Let’s make sure to check the permissions of the files we’re copying.
- After copying, we can list the contents of the destination to verify that the files have been copied successfully:
  ```bash
  ls /mnt/destination/
  ```

If we need any further adjustments or details, please let me know!