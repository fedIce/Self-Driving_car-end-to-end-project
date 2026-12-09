<img width="800" height="448" alt="ezgif-3fe16cc0c9efd9bf" src="https://github.com/user-attachments/assets/e03bc7bf-7e7a-4015-a2c7-06dbc085d2cd" />





# 🏎️ End-to-End Self-Driving Car (Behavioral Cloning)

An end-to-end deep learning project where a Convolutional Neural Network (CNN) is trained to autonomously navigate a simulated driving environment. The model uses behavioral cloning to map raw pixel inputs from a camera feed directly to steering commands.

## 📖 Project Overview
This project demonstrates the full machine learning pipeline for autonomous driving:
1. **Data Collection:** Manually driving a car in a simulator to record camera frames and corresponding steering angles.
2. **Data Preprocessing:** Augmenting the dataset (flipping images, adjusting brightness) to prevent overfitting and handle steering bias.
3. **Model Training:** Training a CNN (based on the NVIDIA End-to-End architecture) to predict steering angles from images.
4. **Autonomous Driving:** Deploying the trained `.h5` model to drive the car in the simulator without human input.

## 🧠 Model Architecture
The model is a Convolutional Neural Network (CNN) designed to extract spatial features from the camera images and output a continuous steering angle. 
*   **Input:** Normalized image frames (Cropped to remove the sky and hood of the car).
*   **Convolutional Layers:** 5 layers with increasing filter sizes (24, 36, 48, 64) to detect edges, curves, and road boundaries.
*   **Fully Connected Layers:** 3 dense layers (100, 50, 10 neurons) to interpret the visual features.
*   **Output:** A single continuous value representing the steering angle.

## 📁 Repository Structure
*   `ML.ipynb`: The main Jupyter Notebook containing data loading, preprocessing, model definition, training, and saving.
*   `model.h5`: The saved, trained weights of the neural network.
*   `model/`, `model_/`: Directories containing model checkpoints and training history.
*   `track/`: Directory containing dataset images and steering log files.
*   `requirements.txt`: List of Python dependencies required to run the project.

## 🚀 Getting Started

### Prerequisites
*   Python 3.8+
*   A modern web browser (to run the driving simulator)
*   The driving simulator executable (e.g., Udacity Self-Driving Car Simulator)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/fedIce/Self-Driving_car-end-to-end-project.git
   cd Self-Driving_car-end-to-end-project
