# 🏋️ AI Real-Time Gym Trainer

An AI-powered real-time fitness coaching application that uses Computer Vision and Pose Estimation to track body movements, monitor exercise performance, count repetitions, and help users maintain proper workout form.

The project aims to make fitness training smarter by providing real-time visual feedback through a webcam.

## 🚀 Features

- **Real-Time Pose Detection:** Detects human body landmarks using MediaPipe.
- **Exercise Tracking:** Tracks workout movements through a live webcam feed.
- **Automatic Rep Counting:** Counts exercise repetitions based on body position and movement angles.
- **Exercise Form Monitoring:** Uses body landmarks and joint angles to evaluate exercise movements.
- **Live Workout Feedback:** Provides real-time feedback during exercise sessions.
- **User Authentication:** Includes a login interface to control application access.
- **Voice Feedback:** Provides audio feedback using text-to-speech.
- **Interactive Dashboard:** Built with Streamlit for a user-friendly experience.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| MediaPipe | Human pose estimation |
| OpenCV | Real-time computer vision |
| NumPy | Numerical computations |
| Pandas | Data handling |
| Streamlit-WebRTC | Real-time webcam streaming |
| gTTS | Text-to-speech feedback |
| Groq | AI integration |
| Python-dotenv | Environment variable management |

## 📂 Project Structure

```text
AI-Real-Time-Gym-Trainer/
│
├── Main App/
│   ├── main.py
│   ├── requirements.txt
│   └── services/
│       ├── auth/
│       ├── config/
│       ├── persistence/
│       ├── state/
│       ├── ui/
│       └── vision/
│
├── LandingPage/
│
├── .github/
│
├── .gitignore
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AnubhavYadav7983/AI-Real-Time-Gym-Trainer-Web.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Real-Time-Gym-Trainer-Web
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate Virtual Environment

**Windows:**

```powershell
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r "Main App/requirements.txt"
```

### 6. Configure Environment Variables

Create a `.env` file in the appropriate application directory and add the required API credentials.

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API keys private. Never upload your `.env` file to GitHub.

### 7. Run the Application

```bash
streamlit run "Main App/main.py"
```

The application will open in your browser, usually at:

```text
http://localhost:8501
```

## 💻 System Requirements

- Python 3.10 or 3.11
- Webcam
- Windows, Linux or macOS
- Stable internet connection for services requiring online access

## 🎯 How It Works

1. Launch the application.
2. Access the application through the login interface.
3. Select an available exercise.
4. Allow webcam access.
5. The application detects body landmarks using MediaPipe.
6. Body positions and joint angles are analyzed using computer vision.
7. Exercise repetitions are tracked based on movement positions.
8. Receive visual and audio feedback during workouts.

## 🔮 Future Improvements

- Add more exercise categories.
- Improve exercise form correction using advanced pose analysis.
- Introduce personalized workout recommendations.
- Add workout history and performance analytics.
- Implement AI-powered fitness coaching.
- Improve user progress tracking.

## 👨‍💻 Author

**Anubhav Yadav**

B.Tech – Artificial Intelligence

- GitHub: [AnubhavYadav7983](https://github.com/AnubhavYadav7983)
- LinkedIn: [Anubhav Yadav](https://linkedin.com/in/anubhav-yadav-066078396)

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub.

---

**Built with Python, Computer Vision and Artificial Intelligence.**