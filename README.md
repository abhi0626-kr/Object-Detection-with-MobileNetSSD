# Object Detection with MobileNetSSD (Caffe)

This folder contains a simple object detection demo using OpenCV's DNN module with the MobileNetSSD model trained in Caffe.

## Contents
- **MobileNetSSD_deploy.caffemodel**: Pretrained model weights.
- **MobileNetSSD_deploy.prototxt**: Model architecture definition.
- **main.py**: Python script that loads the model and runs detection.

## Prerequisites
- Python 3.8+ (Windows)
- OpenCV with DNN support: `opencv-python` (4.x)

Install dependencies:

```bash
pip install opencv-python numpy
```

## Running the script
1. Ensure the following files are in the same folder:
   - `MobileNetSSD_deploy.caffemodel`
   - `MobileNetSSD_deploy.prototxt`
   - `main.py`
2. From this folder, run:

```bash
python main.py
```

If you see an error like:
```
Can't open "MobileNetSSD_deploy.prototxt.txt"
```
Update the script to reference the correct filename (without `.txt`). For example:

```python
prototxt = "MobileNetSSD_deploy.prototxt"
model = "MobileNetSSD_deploy.caffemodel"
net = cv2.dnn.readNetFromCaffe(prototxt, model)
```

## Notes
- The script may open a webcam or process an image depending on its implementation.
- If running from a different working directory, use absolute paths or `os.path.join` to point to the prototxt and caffemodel in this folder.

## Troubleshooting
- If model download fails, you can fetch the caffemodel from the official OpenCV 3rdparty repository:
  https://raw.githubusercontent.com/opencv/opencv_3rdparty/4.x/dnn_samples/dnn/ssd_mobilenet_v1_caffe/MobileNetSSD_deploy.caffemodel
- Verify files are not renamed or suffixed with `.txt` accidentally.
