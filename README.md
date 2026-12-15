# VisionAI · Study focus assistant

[Watch the demonstration](https://oyku-portfolio.vercel.app/vision-ai.html) · [Detection pipeline](detector.py) · [Session logic](focus_manager.py)

A Python desktop application that turns webcam observations into a study-session report with spoken feedback in Turkish. The project combines real-time vision, session state and a feedback interface.

## From camera to report

1. [main.py](main.py) reads camera frames and coordinates the application.
2. [detector.py](detector.py) combines MediaPipe face and hand landmarks with YOLOv8 phone detection.
3. [focus_manager.py](focus_manager.py) tracks observations across the session.
4. [ui.py](ui.py) and [report.py](report.py) present live feedback and a session summary.

## Run locally

Use Python 3.12, a webcam and audio output. Create and activate a virtual environment first.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```

On macOS or Linux, activate with `source .venv/bin/activate`. The detector requires a MediaPipe release with the legacy `mp.solutions` API. The first run may download YOLOv8 nano weights. Press **q** in the camera window to quit.

## Interpretation and privacy

Lighting, camera angle and occlusion affect landmark detection. The score is a heuristic derived from observable behavior. It cannot determine a person's actual attention. Use the application with consenting participants. Spoken feedback uses the online Edge TTS service, which receives the text to synthesize.
