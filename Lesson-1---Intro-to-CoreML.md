# Intro to CoreML

## Intro
- Apple provides 6 pre-trained libraries: https://developer.apple.com/machine-learning/ 
    - Most difference is the size
    - Using mobile net for our smart grocery app
        - Small  
- Before CoreML, in order to use CoreML, had to write a wrapper around Metal Performance Shaders (GPU) or Accelerate (CPU)
    - Now just need to use the CoreML and it decides which library to use under the hood 
- Benefits of CoreML
    - Since it’s located on your device:
        - Data Privacy
        - Free computing power
        - Available offline 
- Can create your own training library and convert to .mlmodel

## Pre - Processing
- Preprocess an image before performing a prediction
- Creates the image in a suitable format
    - Color (RGB vs BGR)
    - Resolution (often has to be done manually)
- Can use apple's [Vision framework](#vision-framework) to alleviate the burden of preprocessing


## Inference
- Process of running inputs through your trained machine learning model and obtaining a prediction


## Vision Framework
- domain specific framework that sits above the CoreML framework
- capable of face tracking, face detection, text detection, shape detection, and barcode detection
