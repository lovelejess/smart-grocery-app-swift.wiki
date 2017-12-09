# Why Build a Custom CoreML Model?
- useful if you want to classify more than just images
  - determining if an image is an endangered species, for example 
- built using a 3rd party training platform

## coremltools
- [coremltools](https://pypi.python.org/pypi/coremltools)
- [coreml documentation](https://apple.github.io/coremltools/coremltools.converters.html)
  - open source python tool by apple that converts custom machine learning models into `.mlmodel`
- three [requirements](https://developer.apple.com/documentation/coreml/converting_trained_models_to_core_ml):
  1. model type - broad machine learning technique used for training
  1. supported model - specific machine learning technique used for training
  1. supported tool - training framework or library used for training


### Handy Commands for Docker:

* `docker run --rm -it -p 8888:8888 -v $(pwd)/notebook:/workspace/notebook convert-coreml`
  * start docker container (`convert-coreml`) in interactive mode (`-it`) on port 8888 (`-p 8888`) and forward it to my container's port 8888 (`:8888`) and kill it when command is killed (`--rm`) and mount my local (`$(pwd)/notebook:`) to docker's (`/workspace/notebook`) 


### Resources


### Converting Keras Model to CoreML snippet:
```
coreml_model = coremltools.converters.keras.convert(model, 
                                                    input_names=['image'],
                                                    image_input_names='image',
                                                    image_scale=2/255.0,
                                                    red_bias=-1,
                                                    green_bias=-1,
                                                    blue_bias=-1,
                                                    output_names=['confidence'], 
                                                    class_labels='labels.txt')
```

* keras pixel values are -1
* coreML are 0-255

* the above code outputs this:
```
input {
  name: "image"
  type {
    imageType {
      width: 299
      height: 299
      colorSpace: RGB
    }
  }
}
output {
  name: "confidence"
  type {
    dictionaryType {
      stringKeyType {
      }
    }
  }
}
output {
  name: "classLabel"
  type {
    stringType {
    }
  }
}
predictedFeatureName: "classLabel"
predictedProbabilitiesName: "confidence"
```