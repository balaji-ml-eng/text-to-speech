# Text to Speech

A Streamlit app that turns text into audio with OpenAI's `tts-1` and `tts-1-hd` models.

## Features
- Six voices
- Download as mp3, opus, aac, flac or wav

## Run
```
pip install -r requirements.txt
streamlit run main.py
```
Enter your own OpenAI API key in the sidebar. Formats other than mp3 are converted with `pydub`, which needs FFmpeg installed.
