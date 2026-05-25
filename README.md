# Titanic Passenger Survival Study

Simple Flask app that serves an interactive webpage to explore Titanic survival rates by class and sex. Data is loaded from seaborn's `titanic` dataset; a small fallback sample is used if the dataset isn't available.

Quick start

1. Create a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate  # on Windows: .venv\Scripts\activate
```

2. Install requirements:

```bash
pip install -r requirements.txt
```

3. Run the app:

```bash
python app.py
```

Open http://127.0.0.1:5000 in your browser.
