# SignEase

SignEase is a webcam-based **ASL alphabet recognition prototype**. It converts an individual hand pose into a candidate label and shows the model's confidence. It does not translate continuous signed conversations, infer ASL grammar, or replace an interpreter.

## What the prototype demonstrates

- **Live recognition:** The React client sends webcam frames to FastAPI. The backend uses MediaPipe to extract 21 hand landmarks (63 coordinates), normalizes them, then runs a TensorFlow/Keras classifier. The UI displays a label and confidence.
- **Practice and calibration experiments:** The UI includes learning and custom-sign screens. The backend can extract normalized landmarks and store sample-based custom prototypes; it does not retrain the base classifier on a user's samples.
- **Current limits:** The prototype is not validated end-to-end for personalized calibration, learning progress, or production account isolation. The backend falls back to guest storage; custom deletion is a stub. No independent accuracy, latency, or cross-signer benchmark is published here.

## Run locally

Use Python 3.10 and Node.js 22.12 or newer in the 22.x line (the frontend uses Vite 7). Run each server in a separate terminal from the repository root.

**Backend**

```sh
cd backend
python -m venv venv
# Windows PowerShell: .\venv\Scripts\Activate.ps1
# macOS/Linux: source venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The backend loads `backend/models/asl_model.h5`, `labels.json`, and `norm.json` at startup. If your checkout does not contain the trained weights, you need the matching model artifact before the prediction API can start. The label list alone is not a trained model.

**Frontend**

```sh
cd frontend
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173), use the guest option, and grant camera access. The default API address is `http://localhost:8000`; set `VITE_API_BASE` in the frontend environment if you run the API elsewhere. On Windows, `start_servers.bat` is also available after dependencies are installed.

## Quick smoke check

1. Open [the FastAPI docs](http://localhost:8000/docs). Confirm that `POST /predict` is listed.
2. In the frontend's camera view, hold a static alphabet hand pose in frame and confirm that a prediction is returned. Repeat with a few different poses to check that the feed updates. This checks the wiring, not model accuracy.
3. If a prediction is missing, check the backend log for a missing model artifact or request error and confirm that the browser granted camera permission.

Other experimental routes include `POST /extract` (static-frame landmarks), `POST /custom/add` (custom samples), and `GET /custom/list` (labels and prototype count). The live API docs are the source of truth for the full endpoint list.

## Repository guide

- [Frontend](frontend): React, Vite, webcam capture, Firebase auth UI, and Three.js practice components.
- [Backend](backend): FastAPI, MediaPipe, OpenCV, and TensorFlow/Keras inference.
- [Model labels](backend/models/labels.json): the exact classifier vocabulary in this checkout.

Contributions are welcome via a feature branch and pull request. For model changes, include the evaluation split and reproducible commands rather than an accuracy claim without a test protocol.
