### Step10: Create Images for `sdb` Inside `Forensics_Projects`

**Task:** Inside the `Forensics_Projects` directory, we will create images for the `sdb` hard drive using the tools `Ewfacquire` and `Dcfldd`.

#### Steps:

1. **Navigate to the Forensics_Projects Directory:**
   - First, we need to navigate to the `Forensics_Projects` directory:
     ```bash
     cd Documents/GitHub/Forensics_Projects
     ```

2. **Create an Image Using `Ewfacquire`:**
   - To create an image in `.e01` format using `Ewfacquire`, we can run the following command:
     ```bash
     sudo ewfacquire /dev/sda1 -t forensics_sda1.e01
     ```
   - In this command:
     - `-i` specifies the input device (in our case, `sda`).
     - `-o` specifies the output file name (we can name it `image.e01`).


3. **Create Split Images Using `Dcfldd`:**
   - Next, we will use `Dcfldd` to create a `.dd` image with two split images. We can do this with the following command:
     ```bash
     sudo dcfldd if=/dev/sda1 of=sda_image.dd split=500M
     ```
   - In this command:
     - `if=` specifies the input file (the `sdb` drive).
     - `of=` specifies the output file name (we can name it `image.dd`).
     - `bs=1M` sets the block size to 1 megabyte.
     - `split=2` divides the output into two files.

4. **Verify the Images:**
   - After the imaging process, we should verify that the images have been created successfully by listing the contents of the directory:
     ```bash
     ls -lh
     ```
### Screenshots

1. **Create an Image Using `Ewfacquire`:**
   - Enter case Number Description  Evidnce number and Examiner name  :
![Screenshot from 2024-09-21 13-01-24](https://github.com/user-attachments/assets/2bc5575c-0d19-477a-b362-d77586188452)

  - All other options stay default

[Video](https://drive.google.com/file/d/1JdUpTAo5YSLvtLx1iPT2hZ_afQtPLsNS/view?usp=sharing)

2. **Create an Image Using `Ewfacquire`:**
![Screenshot from 2024-09-21 13-05-59](https://github.com/user-attachments/assets/7ca4d767-ec9d-4d17-9753-8c23ff069219)
3. use ls 
![image](https://github.com/user-attachments/assets/7e793b42-952b-4874-99e5-41b4d0e04b3e)


### Notes:
- The installation of Sleuth Kit is mentioned in step six of this [Wiki](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-6:-Working-with-Images,-Forensics-Container), and usage instructions are provided in step seven [Wiki](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-7:-Sleuth-Kit).
