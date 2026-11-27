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