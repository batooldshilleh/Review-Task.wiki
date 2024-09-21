### Step8: Use `python evtx_dum.py` to Parse All Event Logs from Windows

**Task:** We will use the `evtx_dum.py` script to parse all event logs from our Windows system.

#### Installation Steps:

1. **Install Python:**
   - We need to ensure that Python is installed on our system. We can check if Python is installed by running:
     ```bash
     python3 --version
     ```
   - If Python is not installed, we can download it from the [official Python website](https://www.python.org/downloads/).

2. **Download the `evtx_dum.py` Script:**
   - First, we will try to install the  library using:
     ```bash
     pip install python-evtx
     ```
   - If we encounter an error message, we should look at the last part of the error which suggests adding `--break-system-packages`. We can run:
     ```bash
     pip install python-evtx --break-system-packages
     ```

3. **Resolve Common Issues:**
   - If we face issues where the commands or libraries are not recognized, we can resolve this by installing the following package:
     ```bash
     sudo apt install python3-evtx
     ```

4. **Run the Script:**
   - Finally, we can use the following command to parse all event logs:
     ```bash
    evtx_dump.py /path/to/event/log |more

     ```
   - We should replace `/path/to/event/logs` with the actual path where our Windows event logs are located.
### Screenshots

1. **Install Python:**
  ![image](https://github.com/user-attachments/assets/8aaa7612-236e-45d0-a5d9-514ca0f66b57)

2. **Download the `evtx_dum.py` Script:**

![image](https://github.com/user-attachments/assets/8bf0d305-4a78-40b5-8fed-3f40f4f87e6e)

![image](https://github.com/user-attachments/assets/6a342e67-59d6-417a-b0dc-4a2fcb2689f9)

3. **Resolve Common Issues:**
![image](https://github.com/user-attachments/assets/d58fafdc-d239-4208-aeac-47a5a5b806bd)

4. **Run the Script:**

- Security.evtx

![image](https://github.com/user-attachments/assets/04169602-ed68-4159-836b-6844849859a7)

- SystemEvt.evtx

![image](https://github.com/user-attachments/assets/50a11e50-3ca6-4a19-8343-37a7f27eb34a)

- Application.evtx

![image](https://github.com/user-attachments/assets/1ad6e1a1-50e4-4bbc-98b5-0022be70f8f4)


### Notes:
- Make sure to have the appropriate permissions to access the event logs.

If we encounter any further issues or need additional assistance, we can reach out for help!