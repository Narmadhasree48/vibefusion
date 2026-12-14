# VibeFusion

**Multimodal Emotion Recognition for Mood Detection and Wellness Alerts**

VibeFusion detects a person's emotion in real time using three sources: **facial expressions** (webcam), **voice tone** (microphone) and **EEG brain signals**. The three predictions are fused into one final emotion, shown live on a web dashboard. If the emotion keeps fluctuating, the system sends an **email alert** to the user and a caregiver.

> Mini Project (19AI701), Team 81, Saveetha Engineering College
> Guide: Dr. Augustian Isaac R, Professor, Dept. of AIML
> Authors: _add your names here_

> **Note:** VibeFusion supports wellness monitoring only. It is **not** a medical or clinical diagnosis tool.

---

## Features

- **Facial emotion detection** from live webcam frames (OpenCV + CNN)
- **Speech emotion detection** from voice (MFCC features)
- **EEG emotion detection** (GAMEEMO dataset)
- **Fusion module**: combines the three predictions using majority voting
- **Real-time dashboard** using Flask and Flask-SocketIO
- **Alternate Streamlit UI** with emotion history and trend graph
- **Alert system**: emails the user and caregiver when emotions change rapidly
- **Live webcam preview** and recent emotion history

## How it works

```
Webcam  -> Face model   -> emotion  \
Mic     -> Speech model -> emotion   > Fusion (majority vote) -> Final emotion
EEG     -> EEG model    -> emotion  /            |
                                                 |-> Web dashboard (real time, SocketIO)
                                                 '-> Emotion history -> fluctuation? -> Email alert
```

1. The user clicks a button (or `vibefusion_main.py` runs in a loop).
2. The server captures a webcam frame and runs the face, speech and EEG modules.
3. `fuse_emotions()` picks the emotion with the most votes.
4. The result is pushed to the browser through SocketIO.
5. The emotion is stored in a history buffer (last 30). If it fluctuates too much, an alert email is sent.

## Tech stack

| Area | Technology |
|---|---|
| Language | Python |
| Camera and image handling | OpenCV |
| Deep learning | TensorFlow / Keras (CNN for face, LSTM for speech and EEG) |
| Audio features | Librosa (MFCC) |
| EEG handling | MNE |
| Web backend | Flask, Flask-SocketIO |
| Alternate UI | Streamlit |
| Data and labels | pandas, scikit-learn, NumPy |
| Alerts | SMTP email, python-dotenv |
| Datasets | MELD (face and speech), GAMEEMO (EEG) |

## Project structure

```
vibefusion/
├── app.py                 # Flask + SocketIO web server and API routes
├── streamlit_app.py       # Alternate Streamlit dashboard
├── vibefusion_main.py     # Loop that runs all modules and sends results to the server
├── fusion.py              # Majority-vote fusion of the three emotions
├── config.py              # Dataset path
├── cam.py                 # Webcam / alert test script
├── meld_data_subset.py    # Builds balanced train/test subsets for MELD
├── eeg_subset.py          # Builds balanced train/test subsets for EEG
├── gen_label.py           # Generates facial label CSV
├── gen_label_eeg.py       # Generates EEG label CSV
├── modules/
│   ├── facial_emotion.py
│   ├── speech_emotion.py
│   ├── eeg_emotion.py
│   └── alert_system.py
├── templates/
│   └── index.html
└── README.md
```

## Installation

```bash
git clone https://github.com/raja-harini/vibefusion.git
cd vibefusion

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

pip install flask flask-socketio python-socketio opencv-python numpy pandas \
            scikit-learn streamlit python-dotenv tensorflow librosa mne
```

### Dataset path

Edit `config.py` and set `DATASET_PATH` to the folder where you saved the GAMEEMO dataset:

```python
DATASET_PATH = r"C:\Users\<you>\vibefusion_data\...\GAMEEMO"
```

### Alert email settings

Create an env file (for example `.env`) in the project root:

```
ALERT_EMAIL_ADDRESS=your_sender@gmail.com
ALERT_EMAIL_PASSWORD=your_app_password
USER_EMAIL=user@example.com
CAREGIVER_EMAIL=caregiver@example.com
```

Use a Gmail **app password**, not your normal password. Never commit this file to GitHub.

## Running the project

**Option 1: Flask web app (real time)**

```bash
python app.py
```

Open `http://localhost:5000`. Optionally, in a second terminal, run the continuous detector:

```bash
python vibefusion_main.py
```

**Option 2: Streamlit app**

```bash
streamlit run streamlit_app.py
```

**Test the alert email**

```bash
python cam.py
```

## API routes (Flask)

| Route | Description |
|---|---|
| `/` | Main dashboard |
| `/get-facial-emotion` | Emotion from the webcam frame |
| `/get-speech-emotion` | Emotion from recorded speech |
| `/get-eeg-emotion` | Emotion from EEG data |
| `/get-combined-emotion` | Fused emotion from all three |
| `/shutdown` (POST) | Releases the camera |

SocketIO events: `send_emotion` (client to server), `update_emotion` and `backend_status` (server to browser).

## Results

| Metric | Value |
|---|---|
| Multimodal accuracy | 85.54% |
| Precision | 91.5% |
| Recall | 87.9% |
| F1-score | 0.91 |
| AUC | 0.94 |
| Facial emotion accuracy | 56.63% |
| Response time | about 200 ms |
| System Usability Score | 81.5 / 100 |

The speech and EEG test sets are small, so their scores should not be treated as real-world accuracy.

## Limitations

- Fusion uses simple majority voting; weighted or attention-based fusion is not implemented yet.
- The facial model is biased toward predicting fear and surprise because of class imbalance.
- The test data is small, so results may not generalise to new users.
- EEG labels in GAMEEMO come from game sessions, not directly from labelled emotions.
- Emotion data is sensitive, so user consent and privacy handling are required.

## Future work

- Weighted or attention-based fusion
- Larger, balanced datasets and better augmentation
- Text / chat emotion analysis
- Extra signals such as heart rate variability and skin response
- Predictive mood analytics and a dashboard for educators

## References

- Y. Wu, Q. Mi, T. Gao, "A Comprehensive Review of Multimodal Emotion Recognition: Techniques, Challenges, and Future Directions," *Biomimetics*, vol. 10, no. 7, 2025. https://www.mdpi.com/2313-7673/10/7/418
