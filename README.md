# Kvasir-SEG: Medical Image Segmentation Using U-Net

A Deep Learning project focused on automatic polyp segmentation in gastrointestinal endoscopic images using a U-Net convolutional neural network. The project applies image processing and semantic segmentation techniques to identify polyp regions and generate pixel-level segmentation masks.

## Project Overview

Colorectal polyps are abnormal tissue growths that can be detected during gastrointestinal examinations. Accurate polyp segmentation can help identify their location and boundaries in endoscopic images.

This project implements a U-Net-based segmentation model using TensorFlow and OpenCV to distinguish polyp regions from surrounding tissue.

## Dataset

The project uses the **Kvasir-SEG** dataset, a publicly available medical image dataset containing gastrointestinal images and their corresponding pixel-level segmentation masks.

- Endoscopic gastrointestinal images
- Ground-truth segmentation masks
- Binary polyp segmentation

Dataset: [Kvasir-SEG](https://datasets.simula.no/kvasir-seg/)

## Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology

The project follows a deep learning image segmentation pipeline:

1. **Data Preparation:** Loading and organizing endoscopic images and their corresponding segmentation masks.
2. **Image Preprocessing:** Processing and preparing images for model training.
3. **U-Net Architecture:** Implementing an encoder-decoder convolutional neural network with skip connections.
4. **Model Training:** Training the segmentation model using the prepared dataset.
5. **Prediction:** Generating pixel-level segmentation masks for input images.
6. **Visualization:** Comparing original images, ground-truth masks, and predicted segmentation results.

## Model Architecture

The project uses the U-Net architecture, a convolutional neural network widely used for biomedical image segmentation.

Its main components include:

- **Encoder (Contracting Path):** Extracts spatial features and captures contextual information.
- **Bottleneck:** Processes high-level feature representations.
- **Decoder (Expanding Path):** Reconstructs spatial resolution to generate segmentation maps.
- **Skip Connections:** Transfer feature information from encoder layers to corresponding decoder layers.

## Results & Visualization

The model generates segmentation masks to identify polyp regions in gastrointestinal images.

The notebook includes visualizations of the segmentation process and model predictions.

## How to Run

1. Clone the repository:

   git clone https://github.com/SobhanEyvazipourKDZ/Kvasir-Segmentation.git

2. Install the required libraries:

   pip install tensorflow opencv-python numpy pandas matplotlib scikit-learn

3. Download the Kvasir-SEG dataset from the official dataset website.
4. Configure the dataset paths in the notebook.
5. Open the Jupyter Notebook.
6. Run the notebook cells sequentially.

## References

- Jha, D., et al. (2020). Kvasir-SEG: A Segmented Polyp Dataset. In International Conference on Multimedia Modeling (MMM).
- Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional Networks for Biomedical Image Segmentation.

## Disclaimer

This project is developed for educational and research purposes. It is not intended for clinical diagnosis or medical decision-making.

## Author

**Sobhan Eyvazipour**

[GitHub](https://github.com/SobhanEyvazipourKDZ)
