# 🎶 YouTube Audio Mashup Creator

---

## 📌 Project Overview

The **YouTube Audio Mashup Creator** is a Python-based automation tool that generates a custom mashup by extracting audio from multiple YouTube videos of a selected singer.

The system downloads videos, trims a specific duration from each, merges them into one final audio file, compresses the result, and delivers it to the user via email.

---

## ⚙️ System Workflow

The application works in the following sequence:

```
User Input (Singer Name, Number of Videos, Duration, Email)
            ↓
Search & Download Videos (yt-dlp)
            ↓
Extract Audio from Videos (MoviePy + FFmpeg)
            ↓
Trim Required Duration (pydub)
            ↓
Combine All Audio Segments
            ↓
Generate Final MP3
            ↓
Create ZIP File
            ↓
Send Email with Attachment (SMTP)
```

---

## 🧠 Key Features

- 🔎 Automatic YouTube search for a given artist
- ⬇️ Download multiple videos programmatically
- 🎧 Convert video files into audio format
- ✂️ Extract first N seconds from each audio
- 🔗 Merge audio clips into a single mashup
- 📦 Generate downloadable ZIP archive
- 📧 Automatically send result to user via email
- 🌐 Web-based user interface using Flask
- 💻 Command Line execution support

---

## 🛠 Technologies & Tools

The project integrates the following technologies:

- **Python 3.11**
- **yt-dlp** – YouTube content downloader
- **MoviePy** – Video to audio conversion
- **FFmpeg** – Backend audio processing engine
- **pydub** – Audio trimming and merging
- **Flask** – Web application framework
- **SMTP (Gmail)** – Email automation

---

## 📥 User Input

The application accepts the following parameters:

| Field Name        | Purpose |
|------------------|----------|
| Singer Name      | Artist whose songs will be downloaded |
| Number of Videos | Total videos to process |
| Duration (sec)   | Length of audio to extract from each video |
| Email Address    | Destination email for final ZIP file |

---

### 🔍 Sample Input

```
Singer Name: Sharry Maan
Number of Videos: 5
Duration: 20
Email: example@gmail.com
```

---

## 📤 Generated Output

After successful execution, the system produces:

- Individual trimmed audio clips
- A combined mashup file (`output.mp3`)
- A ZIP archive containing the final mashup
- Email delivery of the ZIP file to the user

---

## 🖥 User Interface

Below is the web interface used for collecting user input:

![Application Screenshot](Screenshot%202026-02-13%20232429.png)

---

## 🚀 How to Run

### ▶ Command Line Mode

```
python 102303140.py "Singer Name" 5 20 output.mp3
```

### ▶ Web Application Mode

```
python app.py
```

Then open:
```
http://127.0.0.1:5000/
```

---

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Multimedia file handling in Python
- Automation using external APIs/tools
- Backend-to-frontend integration
- Email-based file delivery systems
- Structured software workflow design

---

## 👩‍💻 Developed By

**Bhavuk Mahajan**  
Roll Number: 102303140
Course: Python Application Development
