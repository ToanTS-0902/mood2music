# Mood2Music

An emotion-aware music recommendation application that detects facial or vocal emotion and turns the result into a personalized music discovery experience.

## Highlights

- Facial emotion recognition from uploaded images or webcam captures.
- Speech emotion recognition from browser-recorded audio.
- Music discovery through the YouTube Data API.
- React and TypeScript interface with authentication, user profiles, and prediction history backed by Supabase.
- Two self-trained TensorFlow models packaged behind a Flask REST API.

## Architecture

```text
React + TypeScript client
        |
        | image / audio
        v
Flask inference API
   |             |
Face model    Voice model
   |             |
   +------ emotion ------+
                         |
                 YouTube recommendations

Supabase provides authentication, profiles, and history.
```

## Tech stack

- **Machine learning:** TensorFlow/Keras, MediaPipe, OpenCV, Librosa, NumPy
- **Backend:** Python, Flask, FFmpeg
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Data and auth:** Supabase
- **External API:** YouTube Data API v3

## Repository structure

```text
backend/       Flask inference API and trained models
frontend/      React application
supabase/      Edge functions and project configuration
API_DOCUMENTATION.md
mood2music_schema.sql
```

## Local setup

### Backend

Install Python 3.10 or 3.11 and FFmpeg, then run:

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Set `YOUTUBE_API_KEY` in `backend/.env` to enable live music recommendations. Inference still works without it, but the recommendation list will be empty.

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Fill in the Supabase variables and set `VITE_API_BASE_URL` to the Flask server, normally `http://localhost:5001`.

## Models

- The face pipeline uses a Mini-Xception model trained on FER2013-style seven-class facial-expression data.
- The voice pipeline uses a CNN-LSTM trained on MFCC features for seven-class speech-emotion recognition.
- Application responses group related classes into `Happy`, `Sad`, and `Neutral` experiences before selecting music.

The included weights are the inference artifacts used by the application. Training experiments and raw datasets are intentionally excluded to keep this repository reproducible and free of redistributed personal data.

## API

The primary endpoints are `POST /predict_face` and `POST /predict_voice`. See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for request and response examples.

## My contribution

I served as the primary developer for this academic project. I trained and integrated the emotion-recognition models, implemented the core inference and recommendation logic, and connected the ML backend to the product interface.

## Privacy and limitations

- Uploaded media is processed for inference and should not be retained in source control.
- Emotion recognition is probabilistic and should not be used for medical or high-stakes decisions.
- Performance varies with lighting, camera and microphone quality, language, accent, and background noise.

## Author

**Trần Song Toàn** — AI Engineer  
FPT University, Can Tho Campus  
[transtoanvovankiet@gmail.com](mailto:transtoanvovankiet@gmail.com)
