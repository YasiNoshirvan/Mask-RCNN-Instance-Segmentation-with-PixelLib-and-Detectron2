<div align="center">

# 🎭 Instance Segmentation with Mask R-CNN

### 🖼️ Images · 🎬 Videos · 🎈 Custom Dataset Training

**Exploring instance segmentation with PixelLib and Detectron2 using pre-trained Mask R-CNN models and a small balloon dataset.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-5C3EE8?logo=opencv&logoColor=white)
![Mask R-CNN](https://img.shields.io/badge/Model-Mask%20R--CNN-00897B)
![Project](https://img.shields.io/badge/Type-Learning%20Project-lightgrey)

</div>

## 📸 Before & After — Real Project Output

Below is a comparison made from the **original input image and actual segmentation output** included in this project. The right-hand image shows predicted instance masks and object labels.

<div align="center">
  <img src="assets/comparison_preview.jpg" alt="Before and after: original street image on the left and Mask R-CNN instance segmentation result on the right" width="900">
  <br>
  <sub>⬅️ Original image &nbsp; | &nbsp; 🎭 Instance segmentation output ➡️</sub>
</div>

## 📌 About the project

**Instance segmentation** identifies individual objects in an image and assigns a pixel-level mask to each detected object. Unlike a bounding box, the segmentation mask follows the object's estimated shape.

This repository documents two hands-on approaches:

- **PixelLib + Mask R-CNN:** inference on sample images and videos with a pre-trained COCO model.
- **Detectron2 + Mask R-CNN:** experiments with COCO pre-trained weights and fine-tuning on an annotated **balloon dataset** in Google Colab.

The goal is to practice working with segmentation models and visualize their predictions—not to present a new model architecture.

## 🖼️ Example: input vs. segmented output

The images below are **actual files from the project**, and are displayed directly in this README (not just linked).

| Original image | Instance segmentation result |
|:---:|:---:|
| <img src="./Inputs/dogs_n_cars.jpg" width="390" alt="Original image of dogs, cars, and pedestrians"> | <img src="./Outputs/instance_dogs_n_cars.jpg" width="390" alt="PixelLib instance segmentation output with colored object masks"> |

The model predicts separate colored masks for visible objects such as dogs, cars, and people. Results depend on image quality and the pre-trained model.

### 🎥 Video example

- **Input:** [`Inputs/test_vid2.mp4`](Inputs/test_vid2.mp4)
- **Segmented output:** [`Outputs/seg_video.mp4`](Outputs/seg_video.mp4)

The output video is included so the results can be inspected without running the code.

## ✨ What's included?

### 1. PixelLib: image and video segmentation

`Instance_segmentation_Mask_RCNN_pixellib.py`

- Loads a pre-trained Mask R-CNN model.
- Processes a sample video and saves a segmented video.
- Includes commented examples for segmenting an image or using a webcam.

### 2. Detectron2: model inference and balloon fine-tuning

`Instance_segmentation_Detectron2.ipynb`

- Runs a pre-trained COCO Mask R-CNN model and visualizes predictions.
- Loads polygon annotations from a balloon dataset.
- Registers a custom dataset and configures a one-class Mask R-CNN model.
- Includes a training run and sample validation visualizations.

**Note:** This notebook comes from an older Colab/PyTorch setup. Some installation commands, file paths, and dataset configuration lines need updating for a current runtime. The notebook does not report a quantitative segmentation metric such as mask AP.

## 🗂️ Repository structure

```text
Instance-Segmentation/
├── Instance_segmentation_Mask_RCNN_pixellib.py
├── Instance_segmentation_Detectron2.ipynb
├── requirements.txt
├── assets/
│   └── comparison_preview.jpg
├── balloon_dataset.zip
├── Inputs/
│   ├── dogs_n_cars.jpg
│   ├── 9247489789_132c0d534a_z.jpg
│   ├── test_vid.mp4
│   └── test_vid2.mp4
└── Outputs/
    ├── instance_dogs_n_cars.jpg
    ├── seg_video.mp4
    └── test_vid.mp4
```

## ⚙️ Getting started

### PixelLib script

1. Clone or download this repository.
2. Create a Python environment compatible with the **TensorFlow-based PixelLib Mask R-CNN implementation**.
3. Install the necessary dependencies, including PixelLib. `requirements.txt` lists supporting packages but **does not currently include `pixellib` or Detectron2**.
4. Obtain the compatible pre-trained **`mask_rcnn_coco.h5`** model weights and place them beside the Python script. **The weights are not included in this repository.** Refer to the [PixelLib documentation](https://pixellib.readthedocs.io/en/latest/video_instance.html) for the model and setup details.
5. Update the active video paths in the script to match the folders in this repository:

```python
segmentation_model.process_video(
    "Inputs/test_vid2.mp4",
    frames_per_second=15,
    output_video_name="Outputs/seg_video.mp4"
)
```

6. Run:

```bash
python Instance_segmentation_Mask_RCNN_pixellib.py
```

> ⚠️ The provided script currently uses lowercase `input/` and `output/` paths, while the actual directories are `Inputs/` and `Outputs/`. Its historical TensorFlow/PixelLib dependencies may also require a compatible older Python environment.

### Detectron2 notebook

1. Open `Instance_segmentation_Detectron2.ipynb` in **Google Colab**.
2. Follow the [official Detectron2 installation instructions](https://github.com/facebookresearch/detectron2/blob/main/INSTALL.md) for a compatible PyTorch/CUDA environment instead of assuming the old wheel commands will work unchanged.
3. Upload or extract `balloon_dataset.zip` and update the notebook's Google Drive and dataset paths.
4. Review the notebook before running it: the initial COCO demo refers to `im` before defining it, and some balloon paths, dataset names, and bounding-box settings need correction.
5. Run the demonstration, training, and visualization cells after configuring the environment.

## 🛠️ Tools & technologies

- **Python** — project scripts and notebook
- **OpenCV, NumPy, Matplotlib** — image processing and visualization
- **Mask R-CNN** — object detection with instance masks
- **PixelLib / TensorFlow** — image and video inference
- **Detectron2 / PyTorch** — pre-trained inference and custom dataset fine-tuning
- **Google Colab** — notebook experiments

## ⚠️ Limitations

- This is a **learning and experimentation project**, not a production-ready segmentation system.
- The PixelLib script relies on a separately downloaded model file and a compatible software environment.
- The Detectron2 notebook uses legacy dependency commands and needs small corrections to run on newer Colab environments.
- Model accuracy has **not** been benchmarked in this repository; the included images and videos are qualitative examples.

## 📚 References

- [Detectron2 — official repository](https://github.com/facebookresearch/detectron2)
- [Detectron2 installation guide](https://github.com/facebookresearch/detectron2/blob/main/INSTALL.md)
- [PixelLib — instance segmentation documentation](https://pixellib.readthedocs.io/en/latest/video_instance.html)
- [Mask R-CNN — original implementation by Matterport](https://github.com/matterport/Mask_RCNN)

---

*Built as part of my practical learning in deep learning and computer vision.*
