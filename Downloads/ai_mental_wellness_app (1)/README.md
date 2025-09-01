# AI Mental Wellness Chatbot

This project is a Generative AI-powered chatbot built using **Google Cloud Vertex AI (Gemini)** to support youth mental wellness.

## Features
- Confidential & supportive chatbot
- Uses Vertex AI Gemini model
- Flask-based web application

## Setup

1. Clone this repo & install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Set environment variables:
   ```bash
   export PROJECT_ID=your-gcp-project-id
   export LOCATION=us-central1
   ```

3. Run the app:
   ```bash
   python main.py
   ```

4. Open in browser: `http://localhost:8080`

## Deployment on Google Cloud Run

```bash
gcloud builds submit --tag gcr.io/$PROJECT_ID/mental-wellness-app
gcloud run deploy --image gcr.io/$PROJECT_ID/mental-wellness-app --platform managed
```
