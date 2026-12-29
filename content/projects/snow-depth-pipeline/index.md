---
title: "Snow Depth Extractor"
subtitle: "Computer Vision & ML Pipeline"
core_tags: ["Python", "PyTorch", "ResNet-50"]
weight: 1
github: "https://github.com/kp4ws/snowpoles"
tags: ["Python", "PyTorch", "ResNet-50", "Computer Vision", "Keypoint Detection", "TOML", "CLI", "Data Validation"]
features:
  - "Six-step automated pipeline: baseline selection, scale calibration, labeling, model training, prediction, and seasonal time-series generation"
  - "Dynamic multi-pole architecture: adapted snowPoleResNet50 (Breen et al., 2024) using a centralized config.toml schema to handle variable pole counts and camera orientations per site"
  - "Interactive tooling: custom pole-labeling UI and daytime snow-free baseline picker for raw trail-camera imagery"
  - "Field-validated accuracy: achieved R² of 0.90 and ~4.8 cm MAE against ground-truth weather station data despite shifting poles, camera movement, and obstructions"
tech_stack:
  Pipeline: "Python (CLI), TOML configuration"
  ML / Vision: "PyTorch, ResNet-50 (adapted snowPoleResNet50)"
  Workflow: "Interactive labeling UI, training, evaluation, time-series generation"
  Validation: "Ground-truth weather station data (Russell Creek watershed)"
---
An automated six-step machine learning pipeline built at the Coastal Hydrology Research Lab (VIU) to extract snow-depth measurements from trail-camera imagery across the Russell Creek watershed. Delivered within a 120-hour research window to support LiDAR snowpack validation under dense forest canopy.
