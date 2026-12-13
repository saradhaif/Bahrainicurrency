# Bahraini Currency Detection

## Deployed App [https://bahrainicurrencyapp.streamlit.app/]

## Project Overview

A computer vision project designed to detect Bahraini dinar banknotes in images and identify their denominations. The project uses object detection to locate individual banknotes with bounding boxes and classify them according to their monetary value.

The aim is to demonstrate how computer vision can be applied to currency recognition through an accessible image-based application.

## Supported Denominations

| Class | Denomination |
| --- | --- |
| `BHD_0.5` | ½ Bahraini dinar |
| `BHD_1` | 1 Bahraini dinar |
| `BHD_5` | 5 Bahraini dinars |
| `BHD_10` | 10 Bahraini dinars |
| `BHD_20` | 20 Bahraini dinars |

## Project Workflow

1. Collect images of Bahraini banknotes.
2. Annotate individual banknotes with bounding boxes and denomination labels using Roboflow.
3. Prepare the annotated dataset for object detection model training and evaluation.
4. Train an object detection model to locate and classify banknotes.
5. Integrate the model into a Streamlit application for image-based predictions.

## Application

The application is designed to allow users to upload an image containing Bahraini banknotes and view the detected banknotes and their predicted denominations.

## Technologies

- Python
- Computer vision and object detection
- Roboflow — dataset annotation and preparation
- Streamlit — interactive application interface

## Getting Started

If the repository includes `requirements.txt` and `app.py`, install the dependencies and launch the application from the project directory:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Ensure the trained model weights or model configuration required by the application are available before running it.

## Limitations

Detection performance may vary depending on lighting, image quality, camera angle, overlapping banknotes and the diversity of the training dataset. The project is intended for denomination recognition, not counterfeit detection or banknote authentication.

## Future Improvements

- Expand the dataset with different lighting conditions, backgrounds and banknote orientations.
- Improve detection of partially visible or overlapping banknotes.
- Add real-time camera detection.
- Calculate the total monetary value of detected banknotes.

## Author

Sara Dhaif

[GitHub](https://github.com/saradhaif) | [Portfolio](https://saradhaif.github.io/)
