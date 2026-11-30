
# Patho AI
### AI-Assisted Histopathological Cell Screening

Patho AI is a deep-learning research prototype that analyzes H&E-stained histopathology image patches and classifies them as tumor-associated or non-tumor.

## Features
- Histopathology image upload
- CNN-based binary image classification
- Prediction confidence score
- Grad-CAM heatmap visualization
- Interactive Gradio web interface

## Technologies Used
- Python
- PyTorch
- Torchvision
- Hugging Face Datasets
- PatchCamelyon (PCam)
- NumPy and Matplotlib
- Scikit-learn
- Grad-CAM
- Gradio
- Google Colab

## Model
The project uses a Convolutional Neural Network (CNN) trained on 96 × 96 RGB PCam image patches.

The model performs two-class patch classification:
- Class 0: Non-tumor
- Class 1: Tumor-associated

## Workflow
1. Load the PCam dataset.
2. Preprocess and balance image samples.
3. Train the CNN model.
4. Evaluate model performance.
5. Generate Grad-CAM visualizations.
6. Launch the Gradio interface for predictions.

## Repository Structure
```text
Patho-AI/
├── PathoAI.ipynb
├── requirements.txt
└── README.md
```

## Getting Started
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open `PathoAI.ipynb` in Google Colab.
4. Follow the notebook instructions.
5. Load the trained model checkpoint.
6. Launch the Gradio interface.

## Dataset
PatchCamelyon (PCam) dataset:
https://huggingface.co/datasets/zacharielegault/PatchCamelyon

## Limitations
Patho AI is an educational and research prototype. It is not a clinically validated diagnostic system and must not be used for medical decisions.

The model is designed for PCam-style image patches and is not validated for whole-slide images or other cancer types.
