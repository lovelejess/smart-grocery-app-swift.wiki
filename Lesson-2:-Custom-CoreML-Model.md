# Why Build a Custom CoreML Model?
- useful if you want to classify more than just images
  - determining if an image is an endangered species, for example 
- built using a 3rd party training platform

## coremltools
- [coremltools](https://pypi.python.org/pypi/coremltools)
  - open source python tool by apple that converts custom machine learning models into `.mlmodel`
- three [requirements](https://developer.apple.com/documentation/coreml/converting_trained_models_to_core_ml):
  1. model type - broad machine learning technique used for training
  1. supported model - specific machine learning technique used for training
  1. supported tool - training framework or library used for training


### Handy commands for Docker:

* `docker run --rm -it -p 8888:8888 -v $(pwd)/notebook:/workspace/notebook convert-coreml`
  * start docker container (`convert-coreml`) in interactive mode (`-it`) on port 8888 (`-p 8888`) and forward it to my container's port 8888 (`:8888`) and kill it when command is killed (`--rm`) and mount my local (`$(pwd)/notebook:`) to docker's (`/workspace/notebook`) 
