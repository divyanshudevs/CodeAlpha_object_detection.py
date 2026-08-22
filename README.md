CodeAlpha Object Detection and Tracking

📌 Project Overview

This project is an Object Detection and Tracking system developed as part of the CodeAlpha Artificial Intelligence Internship.

The project uses a pre-trained YOLO model to detect objects in real-time through a webcam and track detected objects using unique tracking IDs.

🚀 Features

- Real-time webcam object detection
- Object classification using YOLO
- Bounding boxes around detected objects
- Object tracking with unique IDs
- Real-time display using OpenCV
- Supports multiple objects simultaneously

🛠️ Technologies Used

- Python
- YOLO
- Ultralytics
- OpenCV
- ByteTrack

📦 Installation

Install the required libraries using:

pip install ultralytics opencv-python

▶️ How to Run

Run the following command:

python object_detection.py

The webcam will open automatically. The system will detect and track objects in real time.

Press Q to close the webcam window.

🔍 How It Works

1. The YOLO model is loaded.
2. The webcam captures video frames.
3. YOLO detects objects in each frame.
4. Bounding boxes and object labels are displayed.
5. The tracking algorithm assigns unique IDs to detected objects.
6. Objects are continuously tracked while they move.

📁 Project Structure

CodeAlpha_Object_Detection/
│
├── object_detection.py
├── yolo11n.pt
└── README.md

🎯 Internship Task

This project fulfills the CodeAlpha AI Internship Task 4: Object Detection and Tracking requirements, including real-time video input, object detection, bounding boxes, and tracking IDs.

👨‍💻 Author Name

Divyanshu Pratap Singh

📄 License

This project was created for educational and internship purposes.