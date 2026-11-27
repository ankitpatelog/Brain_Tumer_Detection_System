# Brain Tumor MRI Classification System

> **Research and educational project only.** This software classifies brain MRI images into three tumor categories. It is not clinically validated and must not be used to diagnose, stage, treat, or make decisions about a patient.

## 1. What this project does

This project provides an end-to-end machine-learning workflow for brain MRI image classification:

```mermaid
flowchart TD
    A["Download raw brain MRI dataset<br/>MAT files"] --> B["Extract files into<br/>1512427/ folders"]
    B --> C["Run convert_mat_to_png.py"]
    C --> D["processed_dataset/<br/>glioma | meningioma | pituitary"]
    D --> E{"Choose workflow"}

    E -->|"Train ensemble"| F["Run train_ensemble.py<br/>or train_ensemble_gpu.py"]
    F --> G["Five trained model files<br/>ensemble_model_1.h5 ... ensemble_model_5.h5"]
    G --> H["Run predict_ensemble.py"]
    H --> I["Validation accuracy<br/>classification report<br/>confusion matrix"]

    G --> J["Provide a new MRI image"]
    E -->|"Use existing model"| J
    J --> K["Run detect_tumor_type_and_stage.py"]
    K --> L["Preprocess image<br/>224 × 224 grayscale"]
    L --> M["Predict tumor class<br/>and confidence"]
    M --> N["Create heatmap and<br/>heuristic stage estimate"]
    N --> O["Save visual result in<br/>detection_results/"]
```

```text
Raw MRI dataset (.mat files)
        |
        v
convert_mat_to_png.py
        |
        v
processed_dataset/<class>/*.png
        |
        v
train_ensemble.py or train_ensemble_gpu.py
        |
        v
five trained .h5 models
        |
        v
predict_ensemble.py / detect_tumor_type_and_stage.py
        |
        v
classification metrics and visual detection result
```

The supported classes are:

| Model class | Meaning in the source dataset |
| --- | --- |
| `glioma` | Glioma MRI image |
| `meningioma` | Meningioma MRI image |
| `pituitary` | Pituitary tumor MRI image |

The project also produces a **heuristic image-based stage estimate** (`Early`, `Intermediate`, or `Advanced`). This stage output is an experimental visualization feature, not a medically meaningful cancer staging system.

## 2. Repository components

### Core workflow

| File | Purpose |
| --- | --- |
| `convert_mat_to_png.py` | Reads the original MATLAB `.mat` files and converts them into PNG images organized by class. |
| `train_ensemble.py` | Main training program. Trains five CNN architectures and saves their models and histories. |
| `train_ensemble_gpu.py` | GPU-oriented variant of ensemble training. Use it from Linux/WSL2 when TensorFlow detects an NVIDIA GPU. |
| `train_cnn_advanced.py` | Alternative single-model CNN training program. |
| `predict_ensemble.py` | Loads all available ensemble models and evaluates their averaged prediction on the validation split. |
| `detect_tumor_type_and_stage.py` | Runs prediction on one MRI image and saves a visual result. |
| `test_tumor_detection.py` | Short wrapper for one-image prediction. |
| `test_model_extraction.py` | Checks whether a compatible saved model can be loaded and prints its architecture. |
| `check_gpu.py` | Reports TensorFlow version, detected GPU devices, and a simple computation test. |

### Results and research support

| Location/file | Purpose |
| --- | --- |
| `detection_results/` | Saved visualizations generated during image detection. |
| `research_figures/` | Existing paper/report figures. |
| `ensemble_history_*.pkl` | Saved histories from earlier ensemble training runs. These are not trained models. |
| `ensemble_info.pkl` | Metadata from an earlier ensemble run. |
| `show_model_metrics.py` | Displays saved training metrics. |
| `generate_*.py`, `extract_*.py` | Utilities used to generate/extract report figures and tables. |
| `TRAINING_RESULTS.md`, `ENSEMBLE_GUIDE.md`, `TUMOR_DETECTION_GUIDE.md` | Project-specific notes and guides. |

### Environment and dependency files

| File/folder | Purpose |
| --- | --- |
| `requirements.txt` | Python package dependencies. |
| `anaconda/` | A bundled Windows Python/Anaconda installation in this copy of the project. |
| `.gitignore` | Excludes the raw dataset, generated processed dataset, large model files, and generated output folders from Git. |

## 3. Required files that are not stored in Git

Large files are intentionally excluded from the repository. A fresh clone needs the following before it can train or predict:

1. **Raw dataset** for conversion, or an already converted `processed_dataset/` folder.
2. **Trained `.h5` model files** to run a prediction without training.

The included `.pkl` files contain training histories only; they cannot perform image classification.

## 4. Setup on Windows (CPU)

Open PowerShell in the project root:

```powershell
cd D:\Brain_Tumer_Detection_System
.\anaconda\python.exe -m pip install -r requirements.txt
.\anaconda\python.exe check_gpu.py
```

The bundled Python can run the project on CPU. Native Windows TensorFlow 2.11+ does not use NVIDIA CUDA GPUs; use WSL2/Linux for modern TensorFlow GPU training.

## 5. Get and prepare the dataset

The converter expects the original Figshare brain-tumor MRI dataset. Download the four archives from the [Figshare dataset page](https://doi.org/10.6084/m9.figshare.1512427), extract them, and arrange them exactly as follows:

```text
Brain_Tumer_Detection_System/
  1512427/
    brainTumorDataPublic_1-766/
      *.mat
    brainTumorDataPublic_767-1532/
      *.mat
    brainTumorDataPublic_1533-2298/
      *.mat
    brainTumorDataPublic_2299-3064/
      *.mat
```

Convert the files:

```powershell
.\anaconda\python.exe convert_mat_to_png.py
```

The expected result is:

```text
processed_dataset/
  glioma/
  meningioma/
  pituitary/
```

Each class directory must contain PNG images before training is started.

## 6. Train the model

### Ensemble training (recommended)

```powershell
.\anaconda\python.exe train_ensemble.py
```

The script uses an 80/20 train/validation split and trains five different convolutional neural network architectures with different augmentation levels. It uses callbacks such as early stopping, learning-rate reduction, and model checkpoints.

It produces:

```text
ensemble_model_1.h5 ... ensemble_model_5.h5        # best checkpoints
ensemble_model_1_final.h5 ... ensemble_model_5_final.h5
ensemble_history_1.pkl ... ensemble_history_5.pkl
ensemble_info.pkl
```

CPU training can take many hours. Do not expect the accuracy stated in older project notes to be guaranteed: results depend on the data split, hardware, TensorFlow version, and training configuration.

### Alternative single-model training

```powershell
.\anaconda\python.exe train_cnn_advanced.py
```

This creates `baseline_brain_tumor_cnn.h5` and its training history.

## 7. Evaluate the ensemble

Once `ensemble_model_1.h5` through `ensemble_model_5.h5` exist, run:

```powershell
.\anaconda\python.exe predict_ensemble.py
```

This program loads the saved models, predicts the validation images, averages the probability outputs, then prints:

- validation accuracy;
- a per-class precision/recall/F1 classification report;
- a confusion matrix.

## 8. Test a new MRI image

Put an image anywhere accessible to the project, then run:

```powershell
.\anaconda\python.exe detect_tumor_type_and_stage.py "D:\path\to\mri_image.png"
```

To save the result without opening a plot window:

```powershell
.\anaconda\python.exe detect_tumor_type_and_stage.py "D:\path\to\mri_image.png" --no-viz
```

The detector automatically looks for one compatible model in this order:

1. `ensemble_model_1_final.h5`
2. `ensemble_model_1.h5`
3. `baseline_brain_tumor_cnn.h5`

It then resizes the image to 224 × 224 grayscale, predicts the three class probabilities, creates a Grad-CAM-style heatmap where possible, and writes the visualization to `detection_results/`.

## 9. GPU training (optional)

With TensorFlow 2.11 or later, current TensorFlow releases do not support CUDA GPU use on native Windows. For an NVIDIA GPU, use WSL2/Ubuntu or Linux:

```bash
# In Ubuntu/WSL2 after installing a supported NVIDIA driver
python3 -m venv ~/brain-tumor-gpu
source ~/brain-tumor-gpu/bin/activate
python -m pip install --upgrade pip
python -m pip install -r /mnt/d/Brain_Tumer_Detection_System/requirements.txt
python -m pip install "tensorflow[and-cuda]"

python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
cd /mnt/d/Brain_Tumer_Detection_System
python train_ensemble_gpu.py
```

The GPU verification command should list at least one `GPU` device before using the GPU training script.

## 10. Troubleshooting

| Problem | Cause and solution |
| --- | --- |
| `FileNotFoundError: ... processed_dataset` | Download/extract the raw data and run `convert_mat_to_png.py`. |
| `No module named cv2` | Run `.\anaconda\python.exe -m pip install -r requirements.txt`. |
| `No ensemble models found` | Train the ensemble first or place compatible `.h5` model files in the project root. |
| `Model not found` during single-image detection | Put one of the supported `.h5` files in the project root. `.pkl` history files will not work. |
| No GPU detected on Windows | CPU training is functional. For TensorFlow 2.11+, configure WSL2/Linux and an NVIDIA GPU. |

## 11. Suggested interview demonstration

For a concise demonstration, show this sequence:

```text
Dataset conversion -> model training/evaluation metrics -> one-image prediction -> saved detection visualization
```

Include the GitHub link, a screenshot of the evaluation output, and a screenshot from `detection_results/`. Describe it accurately as an MRI image-classification research prototype rather than a clinical diagnostic product.
