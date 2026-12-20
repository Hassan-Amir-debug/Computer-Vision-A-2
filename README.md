# Computer-Vision-A-2
# Small Object Detection Using YOLOv8

## Project Overview
This project compares a pretrained YOLOv8n model with a fine-tuned YOLOv8n model for small object detection using the VisDrone dataset.

## Dataset
- Dataset: VisDrone
- Training images: 6,471
- Validation images: 548
- Testing images: 1,610
- Number of classes: 10

## Model Training
- Model: YOLOv8n
- Epochs: 30
- Image size: 640 × 640
- Batch size: 8
- Optimizer: AdamW
- Learning rate: 0.001
- Random seed: 42

## Results
The fine-tuned model improved detection performance compared to the pretrained model.

| Metric | Pretrained | Fine-Tuned |
|---|---:|---:|
| Precision | 0.6317 | 0.6179 |
| Recall | 0.0609 | 0.3490 |
| mAP@0.5 | 0.0328 | 0.2255 |
| mAP@0.5:0.95 | 0.0183 | 0.1290 |
| mAR@100 | 0.0494 | 0.2176 |
| FPS | 56.91 | 58.77 |

## Files
- Computer_Vision_Assignment_2.ipynb: Complete Google Colab notebook.
- Technical_Report.docx: Technical report.
- Realtime_Demo.mp4: Real-time object detection demonstration.
- best.pt: Fine-tuned YOLOv8n weights.
- Results: Evaluation graphs and detection images.

## How to Run
1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Download and prepare the VisDrone dataset.
4. Run the notebook cells in order.

## Tools and Libraries
- Python
- Google Colab
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- TorchMetrics

## Author
Muhammad Hassan Amir  
Roll Number: F2023376400  
University of Management and Technology (UMT)
