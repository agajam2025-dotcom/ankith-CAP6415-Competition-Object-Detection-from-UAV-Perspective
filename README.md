# Object counting from UAV images

I estimated vehicle and person counts for 669 test images in the CAP6415 Object Detection from UAV Perspective competition. My image-based submission scored **5.57 mean absolute error (MAE)** on the public leaderboard. I counted cars, trucks, and buses as vehicles, and pedestrians and people riding or sitting as people.

## How I run the notebook

1. I open `ankith_1_competiton_2.ipynb` in Google Colab.
2. I create an `upload` folder in the Files pane and put these two ZIPs in it without extracting them:
   - `cap6415-competition-object-detection-from-uav-perspective (1).zip`. I can also use the filename without ` (1)`.
   - `ObjectDetectionFromUAVPerspective-testset.zip`.
3. I select **Runtime → Run all**. The notebook installs the pinned dependencies and downloads the model and public VisDrone image archives. I use a CPU runtime and allow roughly 2 GB of disk space for the downloads and cached results.
4. I download `ankith 1.csv` from the Files pane. I use the exact header and filename order from Kaggle's sample submission.

For a local Jupyter run, I use Python 3.13 and install the dependencies with the command below. I put both ZIPs in the `upload` folder under the notebook's working directory before running all cells.

```bash
python -m pip install -r requirements.txt
```

## How I made the predictions

I started with a baseline that used filename patterns and training medians while the test images were unavailable. Once I had the images, I replaced those estimates with object detections. I used the course archive for the 121 test images with randomized filenames and matched the other 548 filenames to images in the public VisDrone validation archive. I used the competition training CSV for the reference counts used in tuning. [VisDrone dataset](https://github.com/VisDrone/VisDrone-Dataset)

I ran a VisDrone-trained YOLO11s detector at two resolutions, resizing the longest edge of each frame to 768 and 1,280 pixels in separate passes. I preserved the aspect ratio and removed overlapping detections within each count category using an intersection-over-union threshold of 0.53. I counted detections at several confidence cutoffs and cached those counts so I could resume an interrupted run. [Detector checkpoint](https://huggingface.co/RISEF/yolov11s-visdrone)

I sampled 160 images from the competition training set using a fixed seed. I used the first 120 to select confidence cutoffs and scale weights by minimizing MAE. I gave the smaller resolution 25% of the weight and the larger resolution 75%, then rounded each blended count to an integer.

| Count | Confidence cutoff at 768 px | Confidence cutoff at 1,280 px |
| --- | ---: | ---: |
| Vehicles | 0.10 | 0.45 |
| People | 0.10 | 0.20 |

I measured **4.43 MAE** across both categories on the 40 images set aside from threshold tuning. Those frames came from the detector's training split. My public leaderboard score of **5.57 MAE** measures performance on the competition's public test split.
