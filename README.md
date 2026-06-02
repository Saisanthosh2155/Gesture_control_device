# 🖐️ Gesture-Control-PC

A computer vision-powered Python application that lets you control your computer using just your hand gestures — no mouse, no touchpad. Move your cursor, click, scroll, minimize, and close windows using natural hand signs captured via your webcam.


## 📌 Features

- 🖱️ **Move Cursor** - Move your open hand in front of the webcam  
- 👊 **Click** - Make a fist gesture  
- ⬆️⬇️ **Scroll** - Hold your index and middle fingers together  
- 📉 **Minimize Window** - Raise your pinky finger  
- 👍 **Close Application** - Show a thumbs-up  
- 👌 **Double Click** - Make an OK sign

## 🛠️ Tech Stack

- **Python**  
- **OpenCV**  
- **MediaPipe**  
- **PyAutoGUI**  
- **Pygame**


## 📦 Installation

1️⃣ Clone the repository:
```bash
git clone https://github.com/Pardhuu66/Gesture-Control-PC.git
cd Gesture-Control-PC
```

2️⃣ Install dependencies:
```bash
pip install -r requirements.txt
```

3️⃣ Run the application:
```bash
python main.py
```


## ⚙️ How It Works

- Uses **MediaPipe** to detect hand landmarks in real-time via webcam.
- Maps specific gestures (fist, open hand, thumb up, etc.) to system actions using **PyAutoGUI**.
- Displays real-time gesture feedback and hand detection using **Pygame** overlay.
