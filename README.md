# 🧘 Yogasthali -- AI-Powered Yoga Trainer

**Making Yoga Smarter with Artificial Intelligence**

Yogasthali is an AI-powered yoga training platform that combines
**Computer Vision, Pose Estimation, and Machine Learning** to help users
practice yoga and improve their posture through interactive feedback.

The application uses PoseNet to detect human body keypoints through a
webcam and a trained neural network to recognize yoga asanas. It
provides an interactive practice environment with pose instructions,
visual guidance, timers, and audio feedback.

-   **GitHub Repository:**
    [vivek-cripto/Yogasthali](https://github.com/vivek-cripto/Yogasthali)
-   **Live Demo:**
    [Yogasthali](https://vivek-cripto.github.io/Yogasthali/)

------------------------------------------------------------------------

## ✨ Key Features

-   **AI-Based Pose Detection:** Detects human body movements using
    PoseNet.
-   **Real-Time Yoga Recognition:** Classifies yoga poses using a
    trained neural network.
-   **17 Body Keypoints:** Extracts 17 keypoints and their X and Y
    coordinates.
-   **Interactive Practice Mode:** Allows users to practice yoga poses
    with real-time camera feedback.
-   **Pose Guidance:** Displays reference images and instructions for
    different yoga asanas.
-   **Audio Feedback:** Provides sound notifications during practice.
-   **Practice Timer:** Includes a timed yoga practice experience.
-   **Learning Section:** Provides information about yoga and different
    asanas.

## 🧘 Supported Yoga Poses

The trained classification model supports six yoga poses:

    No. Yoga Asana
  ----- -------------------
      1 Tadasana
      2 Vrikshasana
      3 Utkatasana
      4 Virabhadrasana I
      5 Virabhadrasana II
      6 Trikonasana

## 🛠️ Technology Stack

  Technology       Application
  ---------------- ----------------------------------------
  JavaScript       Application logic
  HTML5            Web application structure
  CSS3             User interface and styling
  p5.js            Visualization and interactive graphics
  ml5.js           Machine learning integration
  PoseNet          Human pose estimation
  Neural Network   Yoga pose classification

## 🧠 Machine Learning Approach

Yogasthali uses a supervised learning approach to classify yoga poses
based on human body keypoint coordinates.

### 1. Pose Estimation

PoseNet detects 17 human body keypoints from the webcam feed.

### 2. Feature Extraction

Each keypoint provides two coordinates:

-   X-coordinate
-   Y-coordinate

Therefore, the model receives **34 input features (17 keypoints × 2
coordinates)**.

### 3. Neural Network Classification

A neural network implemented using ml5.js classifies the extracted pose
features.

  Parameter        Value
  ---------------- ----------------
  Task             Classification
  Input Features   34
  Output Classes   6
  Framework        ml5.js

### 4. Prediction and Feedback

The model predicts the yoga pose based on extracted coordinates. The
application checks prediction confidence against a threshold and
compares the predicted class with the target pose to provide practice
feedback.

## 🔄 Application Workflow

``` text
       Webcam Input
            |
            v
      PoseNet Model
            |
            v
    Detect 17 Keypoints
            |
            v
   Extract X and Y Values
            |
            v
     34 Input Features
            |
            v
    Trained Neural Network
            |
            v
    Predict Yoga Asana
            |
            v
   Check Prediction Confidence
            |
            v
   Compare with Target Pose
            |
       +----+----+
       |         |
    Correct   Incorrect
       |         |
       v         v
   Progress   Feedback
   to Next    / Retry
     Pose
```

## 📁 Project Structure

``` text
Yogasthali/
│
├── Model development/
├── img/
├── model/
│
├── index.html
├── index.css
├── Yoga.html
├── Yoga.css
├── Practice.html
├── Practice.js
├── Learn.html
├── Instruction.html
├── about.html
├── trainer.html
├── trainer.css
│
├── tadasana.html
├── trikonasana.html
├── utkatasana.html
├── virabhadrasana.html
├── virabhadrasana II.html
├── vrikshasana.html
│
└── README.md
```

*Adjust this structure if the repository's files or folders change.*

## 🚀 Getting Started

### Prerequisites

-   A modern web browser.
-   Webcam access.
-   Internet connection if external JavaScript libraries are loaded
    through a CDN.

### Installation

**1. Clone the repository**

``` bash
git clone https://github.com/vivek-cripto/Yogasthali.git
```

**2. Navigate to the project directory**

``` bash
cd Yogasthali
```

**3. Start a local server**

Using Python:

``` bash
python -m http.server 8000
```

**4. Open the application**

Visit:

``` text
http://localhost:8000
```

Alternatively, open the project in VS Code and launch `index.html` using
the Live Server extension.

**5. Allow webcam access**

Grant camera permission when prompted by the browser, then navigate to
the practice section and select a yoga pose.

## 📸 Screenshots

Add screenshots of the actual application to the `img` directory and
update the filenames below.

### Home Page

![Yogasthali Home Page](img/home.png)

### Yoga Practice

![Yoga Practice Interface](img/practice.png)

### Real-Time Pose Detection

![Pose Detection](img/pose-detection.png)

### Yoga Learning Section

![Yoga Learning](img/learning.png)

## 🔮 Future Enhancements

-   Improve yoga pose classification accuracy.
-   Introduce joint-angle-based posture analysis.
-   Provide specific feedback on incorrect body positions.
-   Expand the collection of supported yoga asanas.
-   Add personalized training plans.
-   Track user performance and practice history.

## 👥 Team

Yogasthali was developed as a collaborative academic project by a team
of five members.

The project involved collaboration across:

-   UI/UX Design
-   Frontend Development
-   Machine Learning
-   Computer Vision
-   Application Integration

## 🎯 Project Objective

The objective of Yogasthali is to demonstrate how computer vision and
machine learning can be integrated into a practical application to make
yoga training more interactive, accessible, and technology-driven.

## 📜 License

This project was developed for educational and academic purposes. Add a
formal license file if you intend to distribute the project under a
specific open-source license.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
**🧘 Yogasthali -- Making Yoga Smarter with AI**
```{=html}
</p>
```
