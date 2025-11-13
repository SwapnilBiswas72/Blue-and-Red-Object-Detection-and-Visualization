# Blue and Red Object Detection and Visualization

This project uses OpenCV and matplotlib in Python to detect and highlight both blue and red objects in a set of images. The script processes multiple photos, identifies blue and red objects based on HSV color segmentation, draws bounding boxes around each detected object, and displays the results in a visual grid.

## Features

- Reads and resizes images for uniform processing
- Converts images to HSV color space for accurate color detection
- Detects both blue and red objects using masking and contour detection
- Draws labeled bounding boxes on each detected object
- Shows all processed images in a grid using matplotlib

## Technologies

- Python
- OpenCV
- NumPy
- Matplotlib

## Usage

1. Update the `image_paths` list in the script with paths to your images.
2. Run the script:
