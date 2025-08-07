# About the Project

## Motion Detection Alert System
This project uses a webcam to detect motion and automatically 
sends an email with a photo of the detected person or object. 
It can be used as a basic security camera or presence detector.
---
**This project is based on a Python course from Udemy** and was created as part of the learning process.

---

### Project Structure
- `main.py` – Main script responsible for motion detection using OpenCV.
- `emailing.py` – Module responsible for sending emails with image attachments.
- `images/` – Temporary folder where images of detected motion are saved.
---
### How It Works
1. The webcam captures live video.
2. The script compares each frame to the initial (background) frame.
3. When motion is detected:
   - It draws a rectangle around the moving object.
   - It saves an image of the frame to the images/ folder.
4. When motion stops:
   - One image is selected.
   - An email is sent with the selected image.
   - All images in the folder are deleted.
---
### Running the Project
1. Set your email credentials in `emailing.py`
   - `SENDER = "your.email@gmail.com"`
   - `RECEIVER = "recipient.address@gmail.com"`
   - `PASSWORD = "your_app_password"`
   
    __Note__: If you're using Gmail, you must generate an App Password instead of using your regular email password.
2. Create the `images` folder (if it doesn't exist yet).
3. Run the main script.
4. Press `q` to quit the program.
