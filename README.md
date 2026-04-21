# Whisper API

API de transcrição com Whisper.

## Rodar
pip install -r requirements.txt
python app.py

## Teste
curl -X POST http://localhost:5000/transcribe -F "file=@audio.mp3"

## Docker
docker build -t whisper-api .
docker run -p 5000:5000 whisper-api
