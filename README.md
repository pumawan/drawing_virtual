# AI-Powered Virtual Painter

# 📌 Overview
> This project is a Real-Time Virtual Drawing Application that allows users to paint in the air using hand gestures. By leveraging Computer Vision and Deep Learning, the application transforms your webcam into a digital canvas, allowing for a touchless creative experience.

# 🎮 Interactive Hand Modes
> The application uses specific hand gestures to switch between different functionalities:
- Selection Mode (Raised Hand/All Fingers Up): Hover over the top-mounted color palette to select your ink. Options include Red, Green, Blue, or an Eraser.
- Drawing Mode (Index Finger Up): A "drawing" state where a digital trail follows your fingertip, allowing you to sketch freely on the live stream.
- Neutral Mode (Clenched Fist): A "standby" state where the brush is lifted, allowing you to move your hand across the screen without drawing or selecting anything.

# 🛠️ Tech Stack
- Python: The core programming language.
- MediaPipe: Used for high-fidelity hand landmark detection and tracking.
- OpenCV: Handles the live camera feed, image processing, and real-time canvas rendering.
- NumPy: Manages the mathematical operations for the drawing canvas (matrix manipulation).

# 🚀 How It Works
1. Hand Tracking: MediaPipe identifies 21 hand landmarks to determine the position of the index finger and the state of other fingers.
2. Logic Engine: The script calculates which fingers are up to determine the current "Mode."
3. Canvas Overlay: A separate transparent canvas is created using NumPy. As the user moves their finger in Drawing Mode, lines are drawn on this canvas.
4. Blending: The drawing canvas is blended with the live webcam feed using OpenCV's bitwise operations to create the final "Virtual Painter" effect.