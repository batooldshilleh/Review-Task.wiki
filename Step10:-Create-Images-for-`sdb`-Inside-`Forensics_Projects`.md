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

   ![Dcfldd Command Screenshot](path/to/screenshot-dcfldd.png)

4. **Verify the Images:**
   - After the imaging process, we should verify that the images have been created successfully by listing the contents of the directory:
     ```bash
     ls -lh
     ```

   ![Verification Screenshot](path/to/screenshot-verification.png)

### Notes:
- The installation of Sleuth Kit is mentioned in step six of this [Wiki](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-6:-Working-with-Images,-Forensics-Container), and usage instructions are provided in step seven [Wiki](https://github.com/batooldshilleh/Digital-Forensics-review-Lecture/wiki/Step-7:-Sleuth-Kit).
