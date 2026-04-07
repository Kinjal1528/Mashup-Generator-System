# Mashup Generator

## Objective

- Download >10 videos of a singer from YouTube  
- Extract audio and trim first *Y* seconds (*Y* > 20)  
- Merge clips into a single mashup  
- Provide CLI and Web interface  
- Email final mashup as ZIP (Web version)  

---

## Command Line Usage

```bash
python <RollNumber>.py "<SingerName>" <NumberOfVideos> <Duration> <OutputFile>
```

**Example:**
```bash
python 102303858.py "Arijit Singh" 15 30 output.mp3
```

### Validations
- Videos > 10  
- Duration > 20 seconds  
- Proper argument handling  

---

## Workflow

1. **Download Videos** → `yt-dlp`  
2. **Extract Audio** → `moviepy`  
3. **Trim Audio** → `pydub`  
4. **Merge Clips** → Final MP3  

---

## Web Version

- Built with Flask  
- Takes user input (name, count, duration, email)  
- Runs in background (threading)  
- Sends mashup as ZIP via email (SMTP)  

---

## Structure

```
Programmmm/
│── 102303858.py
│── download.py
│── convert.py
│── trim.py
│── merge.py

web.py
readme.md
```

---

## Tech Stack

Python, Flask, yt-dlp, moviepy, pydub