# PP-scanner

A single-file Flask version of the passport data extraction dashboard: upload a passport image and read its machine-readable zone (MRZ).

> **Status: superseded** by [Passport-Scanner](https://github.com/saadmaz/Passport-Scanner), which adds a FastAPI backend, check-digit validation, tests and a Next.js frontend.

## How it works

`app.py` serves `index.html` and exposes `POST /api/scan`. It preprocesses the upload with OpenCV, reads the MRZ with PassportEye and Tesseract, and formats the MRZ dates.

## Tech stack

- Python, Flask, Flask-CORS
- OpenCV, Tesseract (`pytesseract`), PassportEye
- Plain HTML front end
- Dockerfile for deployment

## Run locally

You need Python 3 and Tesseract OCR installed.

```bash
pip install -r requirements.txt
python app.py
```

Or with Docker:

```bash
docker build -t pp-scanner .
docker run -p 5000:5000 pp-scanner
```

## Licence

No licence is granted. All rights reserved by Saad Mazhar.
