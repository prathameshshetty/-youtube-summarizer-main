# YouTube Summarizer 🎥

This is a simple Flask web application that uses **Google Gemini AI** to generate summaries for YouTube videos instantly.

## What this app does 📊

**Input:** YouTube video link  
**Output:** AI-generated summary of that video

## Features ✨

- ✅ Paste any YouTube URL
- ✅ Get quick AI summary
- ✅ Option to add your own instructions
- ✅ Runs directly in browser

## How the app works 🔧

1. User enters a YouTube link in the form
2. Flask backend sends the link to Gemini AI
3. Gemini processes the video content
4. Summary is shown in a new browser tab

## Setup Guide (Step-by-Step) 🚀

### 1. Get API Key
- Open Google Cloud Console
- Go to APIs & Services → Credentials
- Click **Create Credentials → API Key**
- Copy the generated key

### 2. Enable API
- Search for **Generative Language API**
- Click **Enable**

### 3. Install and Run


## Go to project folder
cd youtube-summarizer

## Create virtual environment
python -m venv venv
source venv/bin/activate

## Install required packages
pip install -r requirements.txt

## Upgrade library (important)
pip install --upgrade google-generativeai

## Add your API key in app.py
### Replace: API_KEY = "REPLACE THIS WITH YOUR API KEY"

## Run the project
python app.py

| File               | Description                             |
| ------------------ | --------------------------------------- |
| `app.py`           | Main Flask backend code                 |
| `index.html`       | Frontend form (inside templates folder) |
| `requirements.txt` | Required Python libraries               |



| Error           | Solution                                       |
| --------------- | ---------------------------------------------- |
| API not enabled | Enable Generative Language API in Google Cloud |
| Port 8080 busy  | Run: `fuser -k 8080/tcp`                       |
| Invalid API key | Check API key in app.py                        |
| Model not found | Use `gemini-2.5-flash`                         |


#3 Technologies Used 🛠️
1. Flask – backend framework
2. Google Gemini AI – summarization
3. HTML / CSS – frontend
4. Python – backend logic

## File Details 📄
## app.py
1. Handles requests
2. Connects to Gemini API
3. Returns summary

## index.html
### Form with 3 inputs:
1. YouTube link
2. Model selection
3. Extra prompt (optional)
4. Submit button to summarize

## requirements.txt
1. Flask==2.3.3
2. requests==2.31.0
3. debugpy
4. google-generativeai==0.8.6

## How to use 📹
1. Open the form
2. Paste YouTube link
3. Click Summarize
4. View summary in new tab

## License 📜
Free to use and modify.
