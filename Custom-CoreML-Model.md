# Why Build a Custom CoreML Model?
- useful if you want to classify more than just images
  - determining if an image is an endangered species, for example 
- built using a 3rd party training platform

## coremltools
- [coremltools](https://pypi.python.org/pypi/coremltools)
  - open source python tool by apple that converts custom machine learning models into `.mlmodel`
- three [requirements]((https://developer.apple.com/documentation/coreml/converting_trained_models_to_core_ml): 
  1. model type - broad machine learning technique used for training
  1. supported model - specific machine learning technique used for training
  1. supported tool - training framework or library used for training
