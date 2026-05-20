# Drowning Detection Streamlit Dashboard

This small Streamlit app processes `test/Drowning Foootage.mp4` using the provided `model.pt` (place it in the project root if not present). It draws bounding boxes on detected objects and produces a processed MP4.

Prerequisites
- Python 3.8+ installed
- PowerShell (instructions below are for PowerShell)

Install dependencies (recommended inside a virtual environment):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate; python -m pip install -r requirements.txt
```

Run the app:

```powershell
streamlit run app.py
```

Notes
- If your model file has a different name or location, set the path in the sidebar of the app.
- Processing can be slow without GPU. To speed up, run on a machine with CUDA and install GPU-enabled ultralytics dependencies.
