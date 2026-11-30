# surveillance-cvat-annotation
Object detection bounding box annotation practice in CVAT across 10 surveillance and delivery scenes. Labeled Person, Package, and Car classes using tight visible-area boxes and occlusion flags, with annotations exported in YOLO format.
# Surveillance Object Detection Annotation (CVAT)

A small computer vision data annotation exercise using CVAT on a 10-image sample of surveillance and delivery/package scenes.

## Data Source
Sample images were sourced from a public dataset on Roboflow Universe and re-annotated from scratch in CVAT for practice.

## Labels & Rules
- **Labels:** `Person`, `Package`, `Car` (as applicable in frames)
- **Tight boxes:** Bounding boxes are drawn around visible object edges without extra padding.
- **Occlusion:** Partially hidden objects are bounded by their visible area and marked with the `Occluded` flag (`--` border in CVAT).

## Contents
- `images/` — raw sample images
- `annotated_samples/` — screenshots from CVAT showing bounding boxes, labels, and occluded objects
- `yolo_export/` — exported YOLO format annotation files (`.txt`, `obj.names`, etc.)
