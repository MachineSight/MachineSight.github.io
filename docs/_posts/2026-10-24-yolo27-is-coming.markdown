---
layout: post
title: "YOLO27 Is Coming Soon"
date:   2026-10-24 12:30:55 +0100
permalink: /posts/yolo27-is-coming
description: "A preview of Ultralytics YOLO27, its scale-adaptive architecture, supported vision tasks, and preliminary performance."
---


<br>
<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-10/yolo27-overview.png" alt="yolo27 overview" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
    General overview of YOLO27.
  </figcaption>
</figure>
<br>

YOLO has become one of the most influential families of real-time computer vision models. Since the original YOLO formulation introduced by *Redmon et al*. in 2016, successive generations have progressively improved feature extraction, multi-scale prediction, label assignment, and deployment efficiency. Ultralytics continued this evolution with YOLO26, before announcing a different kind of architectural direction for the upcoming YOLO27.

According to the [official Ultralytics YOLO27 documentation](https://docs.ultralytics.com/models/yolo27), YOLO27 is still undergoing final R&D. Model weights and implementation code have not yet been released, and no launch date has been announced. This post therefore describes the preview architecture and preliminary benchmarks rather than a final published model.

### A Family of Scale-Adaptive Architectures

YOLO27 introduces four detection scales: N, S, M, and L. However, unlike earlier YOLO families, the model sizes do not represent only deeper or wider versions of the same architecture. YOLO27 instead specializes its detection design according to model capacity:

- **YOLO27n and YOLO27s** use streamlined CNN architectures optimized for compact, low-latency deployment.
- **YOLO27m and YOLO27l** use query-based transformer decoding for native, NMS-free detection.

This split reflects an important design principle: at a limited computational budget, convolution and dense prediction remain highly efficient, while larger models can spend additional computation on global context and object-level reasoning.

Both architectures preserve one user-facing experience. A YOLO27 checkpoint automatically determines the appropriate training, validation, prediction, and export pipeline through the normal Ultralytics `YOLO` interface.


### Dual-Scale Prediction for Compact Models

Traditional real-time detectors often make predictions at fine, intermediate, and coarse feature resolutions. YOLO27n and YOLO27s remove the intermediate prediction level and predict only from two feature maps: a fine map for small objects and a coarse map for larger objects.


<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-10/yolo27-n-s-architecture.jpg" alt="YOLO27n and YOLO27s dual-scale architecture" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
    YOLO27n/s preserve fine and coarse feature scales, strengthen high-resolution features, and retain the training-only foreground alignment branch.
  </figcaption>
</figure>
<br>

This approach reduces the computation associated with detection-head feature transformations, prediction convolutions, tensor movement, and decoding. YOLO27 compensates for the removed prediction level with a fixed feature-scaling mechanism that balances the fine and coarse representations.

The early, high-resolution feature stage is also widened. It can consequently encode richer edges, textures, local structures, and object boundaries before spatial resolution is aggressively reduced. The result is a deliberate redistribution of representational capacity: compact models spend less capacity on intermediate-scale prediction and preserve more detail for difficult small objects.

The compact variants support two prediction modes:

- **One-to-many prediction with NMS**, selected by default
- **One-to-one prediction without NMS**, selected with `nms=False`

This flexibility allows developers to retain conventional NMS when its accuracy is preferable or remove post-processing entirely for simpler, end-to-end deployment.

### Foreground Alignment Supervision

YOLO27n and YOLO27s also introduce foreground alignment supervision during training. Dense one-to-many supervision provides many positive learning signals, but deployment may use a one-to-one prediction head. That difference can leave an accuracy gap between the training and inference configurations.

YOLO27 addresses this mismatch with a lightweight foreground/background branch used only during training. The branch teaches the model to distinguish object locations from background regions and improves consistency with the final one-to-one detector. According to the preview documentation, it reduces the compact-model training-to-inference gap from approximately 0.9/0.8 mAP in YOLO26n/s to 0.4 mAP in YOLO27n/s.

The branch is removed before inference and export, so it does not increase deployed parameters or runtime latency.

### Query-Based Detection for Medium and Large Models

YOLO27m and YOLO27l replace dense candidate prediction with a fixed set of learned object queries. A transformer decoder refines these queries using image features and directly outputs a compact set of class and box predictions.

The queries act as object-level hypotheses rather than independent predictions at every spatial location. As a result, YOLO27m and YOLO27l can suppress duplicate detections through the architecture itself and operate without an external NMS stage.

YOLO27m retains a convolutional backbone similar in philosophy to YOLO26. Its convolutional feature extractor provides efficient local representation, while the transformer decoder adds object-level global reasoning. This places YOLO27m near the center of the YOLO27 accuracy–latency trade-off.

YOLO27l adopts a more capable hybrid design. It introduces the UltraViT backbone, with self-attention in the deepest feature-processing stage, while retaining an FPN/PAN-style neck for multi-resolution feature aggregation. Applying attention primarily at lower spatial resolutions provides global context without paying the full cost of dense image-level attention.

<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-10/yolo27-m-l-architecture.jpg" alt="YOLO27m and YOLO27l query-based architectures" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
    YOLO27m pairs a convolutional backbone with query decoding, while YOLO27l adds deep-stage self-attention through UltraViT.
  </figcaption>
</figure>
<br>

### Preliminary COCO Performance

The preliminary detection benchmark results on COCO 640-pixel inputs report:

| Model | mAP50-95 | TensorRT 11 FP16 latency | Parameters | FLOPs |
|---|---:|---:|---:|---:|
| YOLO27n | 42.6 | 0.44 ms | 3.0 M | 7.2 B |
| YOLO27s | 50.1 | 0.64 ms | 11.8 M | 28.2 B |
| YOLO27m | 56.4 | 1.01 ms | 24.6 M | 64.6 B |
| YOLO27l | 60.5 | 1.86 ms | 72.3 M | 166.7 B |

The measurements were made on an NVIDIA RTX PRO 6000 and use the NMS-free prediction configuration. YOLO27l is also reported to reach 61.4 mAP at 800-pixel input resolution. These values are preliminary and may change before release.

The progression illustrates the scale-adaptive strategy. YOLO27n and YOLO27s provide the strongest edge-oriented operating points, YOLO27m balances GPU accuracy and throughput, and YOLO27l offers the highest preliminary accuracy.

### Beyond Object Detection

YOLO27 is planned as more than a detector. The preview family also includes instance segmentation, semantic segmentation, depth estimation, classification, pose estimation, and oriented object detection.

Detection, segmentation, pose, and oriented models are expected to support tracking mode for multi-object association across video frames. YOLO27n/s and YOLO27m/l use the same broad architectural split for the detection-related pathways, while semantic segmentation, depth estimation, classification, and oriented detection use CNN-based implementations.

The task-specific naming convention follows the familiar Ultralytics pattern:

- `yolo27n-seg.pt` through `yolo27l-seg.pt`
- `yolo27n-sem.pt` through `yolo27l-sem.pt`
- `yolo27n-depth.pt` through `yolo27l-depth.pt`
- `yolo27n-cls.pt` through `yolo27l-cls.pt`
- `yolo27n-pose.pt` through `yolo27l-pose.pt`
- `yolo27n-obb.pt` through `yolo27l-obb.pt`

These files and weights are currently unreleased, so projects should use YOLO26 until YOLO27 becomes publicly available.

### Choosing a Model

Once released, model selection should follow the target hardware and application rather than parameter count alone:

- **YOLO27n:** embedded cameras, edge AI, IoT vision, and power-constrained devices
- **YOLO27s:** drones, mobile robots, smart cameras, and real-time video
- **YOLO27m:** production GPU deployments that require a strong speed–accuracy balance
- **YOLO27l:** accuracy-critical autonomous, industrial, aerial, and robotic perception

YOLO27n may remain the practical choice for tightly constrained hardware, while YOLO27m or YOLO27l may provide better results on a GPU. The final decision should be validated using the intended resolution, precision, batch size, and target device.

### Preparing a Pipeline

Ultralytics intends to use the existing model interface for YOLO27. The following examples are intended for use after the models and package support are released; they will not work with the current public package:

```python
from ultralytics import YOLO

model = YOLO("yolo27n.pt")
results = model("path/to/image.jpg")

model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640,
)
```

To request the one-to-one NMS-free head for supported YOLO27n/s detection models:

```python
results = model.predict(
    source="path/to/image.jpg",
    nms=False,
)
```

The CLI workflow follows the same convention:

```bash
yolo predict model=yolo27n.pt source=path/to/image.jpg
yolo train model=yolo27n.pt data=data.yaml epochs=100 imgsz=640
```

### What YOLO27 Represents

YOLO27 is an architectural response to a recurring problem in real-time vision: one common network design is not necessarily optimal across every model scale. Compact models benefit from efficient convolution, two-level prediction, and aggressive feature reuse. Larger models have enough capacity to justify set-based prediction, transformer decoding, and global context.

YOLO27 treats architecture itself as a deployment variable. In doing so, it moves the YOLO family beyond simple width and depth scaling toward a distinction between CNN-oriented efficiency and query-based contextual reasoning within a single model ecosystem.

Independent benchmarks, ablation studies, robustness evaluations, and cross-hardware deployment tests will determine how well these preliminary advantages generalize. Until public weights become available, however, the central message is clear: YOLO27 is designed to adapt its prediction architecture to model scale and to make that architectural complexity largely invisible behind the Ultralytics interface.

### References

1. Ultralytics. “<a href="https://docs.ultralytics.com/models/yolo27" target="_blank">YOLO27</a>.” Official YOLO27 documentation and preliminary model preview.
2. R. Sapkota, “<a href="https://www.alphaxiv.org/pdf/2609.yolo27-dual-scale-query-based-vision" target="_blank">YOLO27: An Overview of Dual-Scale Architecture and Query-Based Real-Time Computer Vision</a>,” September 2026.
3. J. Redmon, S. Divvala, R. Girshick, and A. Farhadi, “<a href="https://arxiv.org/abs/1506.02640" target="_blank">You Only Look Once: Unified, Real-Time Object Detection</a>,” CVPR, 2016.