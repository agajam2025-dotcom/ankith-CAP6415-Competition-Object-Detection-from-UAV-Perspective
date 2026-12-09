# Object counting from UAV images

I estimated vehicle and person counts for 669 test images in the CAP6415 Object Detection from UAV Perspective competition. My image-based submission scored **5.57 mean absolute error (MAE)** on the public leaderboard. I counted cars, trucks, and buses as vehicles, and pedestrians and people riding or sitting as people.

## What I use

| File | How I use it |
| --- | --- |
| `ankith_1_competiton_2.ipynb` | I use the notebook to load the images, run the detector, tune the counting settings, and export predictions. |
| `requirements.txt` | I use the pinned versions of NumPy, Pillow, and ONNX Runtime for a local run. |
| Kaggle competition ZIP | I read `training.csv` for the reference counts, `test.csv` for the required filenames, and `sample-solution.csv` for the submission format. |
| Course test-image ZIP | I read the JPEGs with randomized filenames directly from this archive. |
| `ankith 1.csv` | I use this file to submit one pair of predicted counts per test image. |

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

### How I match the images

Before running inference, I check that the test CSV and sample submission list the same 669 unique filenames in the same order. I index the JPEGs by filename and verify that the two archives together cover every submission row. I read the images directly from their ZIPs.

### How I count detections

I ran a VisDrone-trained YOLO11s detector at two resolutions, resizing the longest edge of each frame to 768 and 1,280 pixels in separate passes. I preserved the aspect ratio and removed overlapping detections within each count category using an intersection-over-union threshold of 0.53. For each candidate box, I take the class with the highest confidence, discard detections centered in the image padding, and keep the classes included in the competition definitions. I count vehicles and people separately. I cache the counts for each image, resolution, and confidence cutoff so I can resume inference if the runtime is interrupted and the cache is still available. [Detector checkpoint](https://huggingface.co/RISEF/yolov11s-visdrone)

### How I tune the counting settings

I sampled 160 images from the competition training set using a fixed seed. I used the first 120 to select confidence cutoffs and scale weights by minimizing MAE. I gave the smaller resolution 25% of the weight and the larger resolution 75%, then rounded each blended count to an integer.

| Count | Confidence cutoff at 768 px | Confidence cutoff at 1,280 px |
| --- | ---: | ---: |
| Vehicles | 0.10 | 0.45 |
| People | 0.10 | 0.20 |

## How I check the submission

I write the header `Image,vehicles,people` exactly as it appears in the sample submission. Then I read the generated CSV back, confirm that it contains all 669 filenames in the required order, and check that both count columns contain nonnegative integers.
