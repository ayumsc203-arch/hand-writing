# ✍️ Ramadan Pen

Draw in the air with your hand — no mouse, no touch. Just your index finger and your webcam.

---

## ✨ What Is This?

Ramadan Pen is a hand-tracking drawing app that runs in your browser. It uses your webcam to detect your hand and lets you draw glowing golden lines on screen — just by moving your finger.

---

## 🚀 Getting Started

1. Open `index.html` in your browser (Chrome works best)
2. Allow camera access when prompted
3. Hold your hand up in front of the webcam
4. Start drawing! (see controls below)

> 💡 No installs needed. Everything runs in the browser.

---

## 🎮 How to Draw

| Action | How |
|---|---|
| **Move cursor** | Raise your hand — your index finger tip controls the cursor |
| **Draw** | Hold **Shift** on your keyboard while moving your finger |
| **Stop drawing** | Release **Shift** |
| **Clear the screen** | Press **Space** |

> The cursor is a small gold dot. When you hold Shift, it turns white — that means you're drawing!

---

## 🎨 Visual Style

- **Dark background** — deep Ramadan night feel
- **Gold glowing lines** — warm lantern-like strokes
- **Hand skeleton overlay** — faint gold lines show your detected hand joints

---

## 🧠 How It Works (Simple Version)

1. Your webcam captures video
2. Google's **MediaPipe Hands** AI detects your hand and finds 21 key points (joints)
3. The app tracks your **index fingertip** (point #8)
4. When you hold Shift, it records the fingertip's position every frame and connects those points into a smooth line
5. Everything is drawn live on a canvas layered over the video

---

## 🌐 Browser Support

| Browser | Status |
|---|---|
| Chrome | ✅ Best experience |
| Edge | ✅ Works |
| Firefox | ⚠️ May have issues with MediaPipe |
| Safari | ⚠️ Limited support |

---

## 📦 Dependencies

Loaded from CDN — no install needed:

- **MediaPipe Hands** — AI hand tracking
- **MediaPipe Camera Utils** — webcam handling
- **MediaPipe Drawing Utils** — hand skeleton overlay

---

## 📄 License

MIT — free to use and modify.
