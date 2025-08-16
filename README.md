# Point Cloud Classification with PointNet

This repository contains a complete implementation of PointNet architecture for 3D point cloud classification using the ModelNet10 dataset.

## Overview

PointNet is a deep learning architecture designed to process 3D point clouds directly. This implementation demonstrates:

- **Classification**: Categorizing 3D objects into predefined classes
- **Data Processing**: Converting 3D meshes to point clouds
- **Neural Network Architecture**: PointNet with transformation networks (T-Nets)
- **Visualization**: 3D point cloud visualization and classification results

## Dataset

The project uses **ModelNet10**, a publicly available dataset containing 3D CAD models from 10 different categories:

1. **Bathtub** - Bathroom fixtures
2. **Bed** - Furniture for sleeping
3. **Chair** - Seating furniture
4. **Desk** - Work surfaces
5. **Dresser** - Storage furniture
6. **Monitor** - Computer displays
7. **Night Stand** - Bedside tables
8. **Sofa** - Living room seating
9. **Table** - Various table types
10. **Toilet** - Bathroom fixtures

### Dataset Access

The ModelNet10 dataset is publicly available and can be downloaded automatically by running the notebook. The dataset will be downloaded from:
```
http://3dvision.princeton.edu/projects/2014/3DShapeNets/ModelNet10.zip
```

**Note**: The dataset is approximately 4.8GB and is not included in this repository to keep it lightweight. The notebook will automatically download and extract it when run.

## Project Structure

```
point-cloud-classification/
├── point-cloud-classification.ipynb  # Main Jupyter notebook
├── README.md                         # This file
├── requirements.txt                  # Python dependencies
├── .gitignore                       # Git ignore rules
└── report.md                        # Detailed project report
```

## Features

### 1. Data Processing
- Automatic dataset download and extraction
- Mesh to point cloud conversion using trimesh
- Point sampling (2048 points per object)
- Data augmentation with jittering and shuffling

### 2. PointNet Architecture
- **Input Transformation Network (T-Net)**: Learns spatial transformations for input points
- **Feature Transformation Network (T-Net)**: Learns transformations for feature space
- **Convolutional Layers**: 1D convolutions for feature extraction
- **Global Max Pooling**: Aggregates global features
- **Classification Head**: Dense layers with dropout for final classification

### 3. Model Specifications
- **Input**: 2048 points × 3 coordinates (x, y, z)
- **Output**: 10 class probabilities
- **Parameters**: ~457,779 total parameters
- **Architecture**: PointNet with orthogonal regularization

### 4. Training
- **Optimizer**: Adam with learning rate 0.001
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Sparse Categorical Accuracy
- **Epochs**: 20
- **Batch Size**: 32

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip or conda package manager

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nittin-murthi/point-cloud-classification.git
   cd point-cloud-classification
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

5. **Open the notebook**:
   - Open `point-cloud-classification.ipynb`
   - Run all cells to execute the complete pipeline

## Usage

1. **Data Download**: The notebook will automatically download the ModelNet10 dataset (~4.8GB) on first run
2. **Data Processing**: Meshes are converted to point clouds with 2048 points each
3. **Model Training**: PointNet is trained for 20 epochs
4. **Evaluation**: Results are visualized with 3D point cloud plots showing predictions

## Results

Based on the training results shown in the notebook:

- **Training Accuracy**: ~54% (varies by epoch)
- **Model Performance**: Successfully classifies various 3D objects
- **Visualization**: 3D point cloud plots with predicted vs actual labels

### Sample Results
The model correctly classifies:
- ✅ Chair → Chair
- ✅ Bed → Bed  
- ✅ Table → Table
- ✅ Toilet → Toilet

Some challenging cases:
- ❌ Monitor → Dresser (misclassification)
- ❌ Desk → Monitor (misclassification)

## Technical Details

### PointNet Architecture Components

1. **Input T-Net**: 3×3 transformation matrix
2. **Feature T-Net**: 32×32 transformation matrix
3. **Convolutional Layers**: Multiple 1D conv layers with batch normalization
4. **Global Features**: Max pooling across point dimension
5. **Classification**: Dense layers with dropout

### Key Innovations
- **Orthogonal Regularization**: Ensures transformation matrices are orthogonal
- **Symmetric Functions**: Global max pooling ensures permutation invariance
- **T-Net Transformations**: Learn optimal spatial alignments

## Dependencies

- **TensorFlow 2.x**: Deep learning framework
- **Trimesh**: 3D mesh processing
- **NumPy**: Numerical computations
- **Matplotlib**: Visualization
- **Jupyter**: Interactive development

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this implementation.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Original PointNet paper: "PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation"
- ModelNet10 dataset creators
- TensorFlow and Keras communities

## Contact

For questions or support, please open an issue on GitHub.
