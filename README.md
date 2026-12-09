# RZV YOLOX

A C++ package providing YOLOX object detection models optimized for Renesas RZ/V processors with DRP-AI acceleration support.

## Overview

This package implements YOLOX Detection for standard object detection with axis-aligned bounding boxes

The classes are designed to be used via the ``rzv_model::BaseModel`` interface (from dependency rzv_model) and override the YOLOX-specific post-processing.

## Features

* YOLOX Detect model support (axis-aligned bounding boxes)
* Implements ``rzv_model::YoloxModel`` deriving from ``rzv_model::BaseModel``

## Usage

For preparing the AI model files and converting to the DRP-AI compatible format, please refer to the:
- [YOLOX documentation](https://github.com/Megvii-BaseDetection/YOLOX)
- [RUHMI MPU DRP-AI3](https://github.com/renesas/ruhmi-mpu-drp-ai3): the models must be compiled with RUHMI MPU DRP-AI3 (see `rzv_model`). The `hand_models` repository has YOLOX compile scripts and a tutorial in `compilation/tutorial_model_compilation.md`.

### Basic YOLOX Detection

```cpp
#include "rzv_yolox/yolox_model.hpp"

// Create model instance
auto model = std::make_unique<rzv_model::YoloxModel>();

// Configure model
std::vector<std::string> class_names = {"person", "car", "bicycle", "dog", "cat"}; // Must match model training
model->set_class_names(class_names);
model->set_confidence_threshold(0.5f);
model->set_iou_threshold(0.4f);

// Load model
model->load("path/to/yolox_model");

// Process image
cv::Mat bgr_image = cv::imread("image.png");
// Convert BGR → RGBA
cv::Mat rgba_image;
cv::cvtColor(bgr_image, rgba_image, cv::COLOR_BGR2RGBA);
// Convert RGBA → YUV422 YUYV
cv::Mat yuv422_image = rzv_model::Utils::rgba_to_yuv422(rgba_image, rzv_model::YUV422Format::YUYV);

// Run inference
auto object_image_input = rzv_model::ModelInput{yuv422_image, cv::Rect(0, 0, yuv422_image.cols, yuv422_image.rows)};
auto result = model->run<rzv_model::YOLOXDetectionResult>(object_image_input);

// Process results
for (const auto & detection : result->detections) {
  if (detection.is_valid) {
    std::cout << "Class: " << detection.class_name << " Confidence: " << detection.confidence
              << " BBox: [" << detection.bbox.x << ", " << detection.bbox.y << ", "
              << detection.bbox.width << ", " << detection.bbox.height << "]" << std::endl;
  }
}
```

## Configuration Options

### Model Parameters

```cpp
// Set confidence threshold (0.0 - 1.0)
model->set_confidence_threshold(0.5f);

// Set NMS threshold (0.0 - 1.0)
model->set_iou_threshold(0.4f);

// Set custom class names, the size must match the model's trained classes
std::vector<std::string> custom_classes = {"class1", "class2", "class3"};
model->set_class_names(custom_classes);
```

## ROS2 Integration
This package optionally provides a CMake integration module to simplify usage in ROS2
packages. When enabled, the exported CMake files allow other ROS2 nodes to link against
this model framework using `find_package(rzv_yolox)` and `ament_target_dependencies`.

It can also be built as a standalone C++ library using
make or CMake when ROS2 dependencies (ament and other ROS packages) are removed.

## Dependencies

- rzv_model (base model interface)
- OpenCV

## License
This package is licensed under Apache 2.0.