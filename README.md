# Hand tracking script

### About:

This is a small personal project I built to experiment with real-time hand tracking using Mediapipe and OpenCV. The script captures video from your webcam, detects a hand in the frame, and draws all 21 hand landmarks in real time.


## Requirements:

- Python 3.10+
- A webcam
- Mediapipe
- OpenCV

I recommend installing everything using `pip`

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

pip install -r requirements.txt
```

## Run the script:

```bash
python main.py
```

Press Q to quit.

Enjoy!
