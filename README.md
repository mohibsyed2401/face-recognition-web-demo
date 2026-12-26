# Facial Recognition Web Demo

An academic computer-vision prototype built by Syed Mohibuddin using Python, Flask, OpenCV and DeepFace. It demonstrates locally enrolled face matching and a webcam-based Flask interface. This is a code-only copy: no images, enrolled identities, metadata or precomputed biometric data are included.

## Highlights
- Webcam enrollment: capture up to 20 frames for a consenting participant.
- Live video stream served by Flask, with FaceNet embeddings through DeepFace and distance-based matching.
- Prototype emotion classification and a simple HTML/CSS/JavaScript interface.

## Getting started
Use a local computer with a supported Python environment, a webcam and model dependencies.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`. Register a consenting participant, then use the webcam capture window. The app creates its local dataset and registration metadata as needed. The first launch may need to download model weights. Dependency versions may need adjustment for your OS/Python version.

## Project structure
- `app.py` — Flask routes and registration flow
- `recognizer.py` — local webcam capture, FaceNet comparison and streaming
- `templates/index.html` — demonstration interface
- `static/` — supporting CSS and JavaScript

## Privacy and limitations
This is an educational local prototype, not a production identity or surveillance system. Use only your own or explicitly consenting participants’ images; do not upload captures or registration metadata. Facial and emotion classifications can be inaccurate and must not be used for consequential decisions. Never expose the Flask development server publicly; the original example uses a placeholder secret and debug mode. The progress bar is illustrative, not measured capture progress. No accuracy benchmark is claimed.

## Author
Syed Mohibuddin — [Portfolio](https://syed-mohibuddin-portfolio.dappertrillium16.chatgpt.site) | [LinkedIn](https://www.linkedin.com/in/syed-mohibuddin-1a8a03358/)
