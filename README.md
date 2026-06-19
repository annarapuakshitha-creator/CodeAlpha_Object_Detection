# CodeAlpha - Object Detection and Tracking

## Overview

This project is developed as part of the CodeAlpha Artificial Intelligence Internship.

The application uses the YOLOv8 (You Only Look Once) object detection model to detect and track objects in real-time through a webcam. The system identifies various objects such as persons, mobile phones, bottles, laptops, chairs, and more by drawing bounding boxes around detected objects.

## Features

- Real-time object detection
- Webcam-based detection
- Bounding box visualization
- Object class identification
- Confidence score display
- Fast and accurate YOLOv8 model

## Technologies Used

- Python
- OpenCV
- YOLOv8 (Ultralytics)
- NumPy

## Project Structure

```
CodeAlpha_Object_Detection/
│
├── app.py
├── requirements.txt
├── README.md
├── screenshot.png
└── venv/
```

## Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project folder

```bash
cd CodeAlpha_Object_Detection
```

3. Create virtual environment

```bash
python -m venv venv
```

4. Activate virtual environment

```bash
venv\Scripts\activate
```

5. Install dependencies

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python app.py
```

The webcam will open and start detecting objects in real time.

Press **Q** to quit the application.

## Sample Output

The application can detect:

- Person
- Cell Phone
- Laptop
- Bottle
- Chair
- Backpack
- Book
- TV
- Dog
- Cat

and many other common objects.

## Future Enhancements

- Object counting
- Multi-object tracking
- Custom object training
- Video file detection
- Detection analytics dashboard

## Author

Developed by Akshitha Annarapu