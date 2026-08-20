# Fish Kinematics Analysis Using Computer Vision

**English** | [Русский](README_RU.md)

A computer vision pipeline for analyzing fish swimming kinematics from experimental video recordings.

The code was developed as part of the research conducted for the scientific paper **“Analysis of Kinematic Parameters of Fish Cruising Motion”** and is intended to provide a reproducible workflow for processing experimental data.

The pipeline tracks fish motion across video frames, determines its trajectory and characteristic body landmarks, and calculates the main kinematic parameters of swimming motion.

The resulting data can be used to study biomimetic locomotion and support the development of bio-inspired underwater robotic systems.

## Features

The project implements a complete experimental video processing pipeline:

- loading video and selecting the time interval for analysis;
- defining regions of interest (ROI) for the top view and mirror view;
- frame-by-frame extraction of the selected regions;
- image normalization and binarization;
- fish contour segmentation using OpenCV;
- tracking fish position across consecutive frames;
- detecting the position of the head and body center;
- reconstructing and linearly approximating the swimming trajectory;
- manual annotation of characteristic body landmarks: head, joint, and tail;
- calculating normalized lateral displacements of the selected landmarks;
- calculating swimming velocity and acceleration;
- estimating tail-beat frequency;
- visualizing and saving the analysis results.

## Processing Pipeline

The main processing pipeline is implemented as a Jupyter Notebook that guides the user through the complete analysis workflow:

Video → ROI → Frames → Segmentation → Contour → Tracking → Trajectory → Landmark Annotation → Kinematic Parameters

Most image-processing operations are performed automatically using OpenCV. Manual annotation is used to identify characteristic body landmarks required for the kinematic analysis.

## Outputs

The pipeline produces:

- fish position coordinates for each video frame;
- coordinates of characteristic body landmarks;
![характерные точки](data/for_readme/image-1.png)
- an approximated swimming trajectory;
![аппроксимированная траектория](data/for_readme/image.png)
- normalized lateral displacements of the head, joint, and tail;
![относительные перемещения](data/for_readme/image-2.png)
- swimming velocity;
- acceleration;
- tail-beat frequency.

Generated data and visualizations are stored in the `data/` directory.

## Project Structure
```text

.
├── data/
│   ├── annotated/              # manually annotated frames
│   ├── contours/               # contour detection results
│   ├── imgs/                   # extracted regions of interest
│   ├── for_readme/             # images for readme
│   └── ...                     # analysis tables and output files
│
├── src/
│   └── fish_kinematics_pipeline.ipynb
│
├── README.md
└── README_RU.md

```

## Technologies

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Usage

1. Clone the repository.
2. Install the required dependencies.
3. Place the experimental video in the `data/` directory.
4. Specify the video path at the beginning of `fish_kinematics_pipeline.ipynb`.
5. Run the notebook cells sequentially.

During processing, the user will be asked to manually:

- define two regions of interest (ROI);
- specify the initial fish position;
- annotate characteristic body landmarks on the analyzed frames.

## Scientific Context

This project is part of research on fish swimming kinematics and bio-inspired underwater robotics.

Quantitative analysis of biological locomotion can provide insight into swimming patterns and body kinematics that may be applied to the design and evaluation of biomimetic propulsion systems and underwater robots.

## Publication

E. M. Khatsanova et al., **“Analysis of Kinematic Parameters of Fish Cruising Motion.”**

DOI / publication link: *to be added.*

## Author

**Evgeniya Khatsanova**

Robotics and Computer Vision Engineer

Research interests: computer vision, 3D vision, underwater robotics, and bio-inspired locomotion.
