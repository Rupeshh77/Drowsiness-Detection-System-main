# Real-Time Eye State Detection & Drowsiness Alert System

A real-time eye state detection system that uses a **CNN model + webcam feed** to detect whether a person’s eyes are **open or closed** and triggers **audio alerts** when prolonged eye closure is detected.  
Designed for **drowsiness detection** use cases such as driver fatigue monitoring.

---

## 🔍 How It Works 

1. Webcam captures live video feed.
2. Eyes are detected using **Haar Cascade Classifier**.
3. Each detected eye is:
   - Cropped
   - Resized to `64 × 64`
   - Normalized
   - Passed into a **trained CNN model**
4. Predictions from both eyes are averaged.
5. Based on eye-closure duration:
   - **> 1.5 seconds** → Warning beep
   - **> 2.5 seconds** → Continuous alarm (horn)

If eyes reopen, all alerts are stopped and timers reset.

---

## 🧠 Model Details

- **Model file:** `mrl_eye_state_model.h5`
- **Input shape:** `64 × 64 × 3`
- **Output:**  
  - `0 → Closed`
  - `1 → Open`
- Predictions are averaged across both eyes for stability.

> The model is assumed to be trained on the **MRL Eye Dataset** or a similar eye-state dataset.

---

## 🔊 Alert Logic

| Eye Closed Duration | Action |
|--------------------|--------|
| < 1.5s             | No alert |
| ≥ 1.5s             | Play `beep.wav` once |
| ≥ 2.5s             | Play `horn.mp3` in infinite loop |
| Eyes Open          | Stop all sounds & reset state |

---

## 📁 Project Structure

```text
.
├── mrl_eye_state_model.h5   # Trained CNN model
├── beep.wav                # First warning sound
├── horn.mp3                # Continuous alarm sound
├── eye_detection.py        # Main script
└── README.md
