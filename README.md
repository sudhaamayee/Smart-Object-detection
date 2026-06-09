# Smart Object Detection System using YOLO

This project implements a real-time object detection system using the YOLO (You Only Look Once) algorithm. The system is capable of detecting multiple objects such as people, vehicles, and everyday items in images or video streams.

YOLO is a deep learning-based approach that processes the entire image in a single pass, making it highly efficient and suitable for real-time applications. The detected objects are highlighted using bounding boxes along with their class labels and confidence scores.

This project demonstrates how computer vision and deep learning techniques can be used for practical applications such as surveillance, crowd monitoring, and smart security systems.
# Objective

The main objective of this project is to develop a real-time object detection system using the YOLO algorithm.

The specific objectives include:

- To detect multiple objects such as person, car, and mobile phone in an image or video.
- To display bounding boxes around detected objects.
- To show class labels along with confidence scores.
- To understand the working of YOLO in real-time detection.
# Theory

Object detection is a computer vision technique used to identify and locate objects within an image or video. It involves two main tasks: classification (what the object is) and localization (where the object is located).

YOLO (You Only Look Once) is a popular object detection algorithm that performs both tasks simultaneously in a single pass through the image. Unlike traditional methods that scan the image multiple times, YOLO divides the image into a grid and predicts bounding boxes and class probabilities at once, making it very fast and efficient.

A bounding box is a rectangular box drawn around an object to indicate its location. Each detected object is assigned a class label and a confidence score that represents how certain the model is about the prediction.

Intersection over Union (IoU) is a metric used to evaluate the accuracy of object detection. It measures the overlap between the predicted bounding box and the actual object.

This project uses a pre-trained YOLO model that has been trained on a large dataset containing common objects. The model can detect multiple objects in real-time with high speed and reasonable accuracy.
# Methodology

The project follows these steps:

1. Install required libraries such as Ultralytics YOLO and OpenCV.
2. Load the pre-trained YOLO model.
3. Upload an image for object detection.
4. Read and process the image using OpenCV.
5. Apply the YOLO model to detect objects in the image.
6. Draw bounding boxes around detected objects.
7. Display object labels and confidence scores.
8. Analyze the detection results.
