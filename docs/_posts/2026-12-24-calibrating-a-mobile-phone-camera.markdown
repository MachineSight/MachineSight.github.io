---
layout: post
title: "Calibrating a Mobile Phone Camera"
date:   2026-12-24 12:30:55 +0100
permalink: /posts/camera-calibration
description: "How to estimate a mobile phone camera's intrinsic matrix with a printed checkerboard, Open Camera and OpenCV - from capturing calibration images to reading the resulting focal lengths, principal point and distortion coefficients."
---

<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-09/intro-img.png" alt="render of a 3d reconstructed vehicle point-cloud" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
    A 3D reconstruction showing a vehicle's point-cloud and camera positions.
  </figcaption>
</figure>
<br>

In an <a href="https://machinesight.github.io/posts/the-science-behind-image-formation" target="_blank">earlier post</a>, we explained how the 3D world is projected onto a 2D image through a camera. We separated this mapping into two parts: the **extrinsic** parameters, which say where the camera is posed in the world, and the **intrinsic** parameters, which say how the camera itself turns a point expressed in camera coordinates into pixel coordinates.

The extrinsics change every time the camera moves. The intrinsics, on the other hand, belong to the camera: they are fixed by its lens and sensor. However, they are only fixed for a particular configuration - a particular resolution, a particular zoom level, and, to a lesser extent, a particular focus distance. For a phone camera, we cannot simply read them off a datasheet with any confidence. We have to measure them. This measurement process is what we call **camera calibration**.

In this post, we will do exactly that for a mobile phone camera, using only the phone itself, a checkerboard printed on A4 paper, the Open Camera app, and the OpenCV library. As we lay the foundation for a future post on 3D reconstruction, we will walk through the end-to-end pipeline, together with the math behind it, to obtain the pinhole intrinsic parameters ($f_x$, $f_y$, $c_x$, and $c_y$) of the phone camera.

## Installing Open Camera

A phone's default camera app is mainly designed for photorealism. Between one photo and the next, it may change the focus, the exposure, the white balance, or even the resolution and crop, all in pursuit of a pleasing image. For ordinary photography this is desirable. For calibration it is a problem: if the camera settings change from image to image, then the intrinsics change with them, and there is no longer a single $K$ that describes all the images.

To avoid this, we employ **Open Camera**, an application that offers flexibility and advanced settings with which to control the imaging process. It is freely available on the Android Play Store. With it, we can do what calibration requires:

- Fix one resolution for all the photographs, and turn digital zoom off.
- Lock the focus at the distance of the calibration board, and lock the exposure and white balance, so that neither hunts from shot to shot.

In our case, all 24 photographs used in this post were taken at $3072 \times 4080$ pixels. This consistency matters more than it might appear, and we will check it explicitly in code before doing anything else.

## The Checkerboard Pattern

<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-12/7x10_checkerboard.png" alt="7x10 checkerboard" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
   Download and print the checkerboard pattern <a href="https://github.com/MachineSight/Mobile-Phone-Camera-Calibration/blob/main/checkerboard_6x9_25mm_A4.pdf" target="_blank">here</a>.
  </figcaption>
</figure>
<br>

Calibration requires that the camera coordinates of some image points are known. In other words, we need points whose 3D positions we know exactly, so that we can match them against their 2D projections in the images. A checkerboard (or chessboard) pattern with square blocks is one easy way to do this: the corners where black and white squares meet are easy to detect in an image, and their positions on the printed sheet are known by construction.

I generated a pattern of $7 \times 10$ squares with 25 mm sides, to be printed on A4 paper at 100%, or actual size. It therefore has $6 \times 9 = 54$ **inner corners** - the corners that lie strictly inside the pattern - and it is these 54 corners that we will detect and use. We can then place the origin of a board coordinate system at one inner corner, let $x$ run along one edge of the pattern and $y$ along the other, and write every inner corner as a point on the plane $Z = 0$:

$$
P = (i \cdot s,\; j \cdot s,\; 0), \qquad i = 0, \dots, 5, \quad j = 0, \dots, 8
$$

where $s$ is the side length of one square.

Here, however, we must be careful, and this is where many otherwise careful calibrations go wrong. Printers do not always respect the 100% setting. In our case, when I measured the printed sheet with a ruler, each square measured **22.5 mm**, not the nominal 25 mm - the pattern had been scaled to about 90% on its way to the page. To make this check easy, the printed sheet also carries a reference bar labelled "This bar must measure 50 mm". After printing, measure yours in the same way, and use the *measured* value.

It is worth noting what this does and does not affect. The square size only sets the unit in which the board coordinates, and therefore the recovered translations, are expressed. If we described the board in units of squares, we would obtain exactly the same $K$; we would simply not know whether a translation of, say, 20 meant 20 mm or 20 squares. Since later applications such as 3D reconstruction need metric distances, we use the measured $s = 22.5$ mm.

<figure style="margin: 0; width: 100%; text-align: center;">
  <img src="/assets/images/2026-12/taped-checkerboard.jpg" alt="7x10 checkerboard taped to a flat surface" style="display: block; margin: 0 auto; max-width: 100%; max-height: 62vh; width: auto; height: auto;" />
  <figcaption style="margin-top: 0.75rem; text-align: center;">
    The printed checkerboard sheet, taped flat to a rigid surface.
  </figcaption>
</figure>
<br>

The sheet must also be mounted flat. Calibration assumes that all the board points lie on one plane, so a curled or bent sheet quietly violates the model we are about to fit. Tape the corners down onto a rigid, flat surface - a board, a desk, or a wall - and keep the paper flat while photographing it.

## Photographing the Checkerboard

With the board mounted, we photograph it many times from many different viewpoints. Twenty or so images are a good starting point; we used 24. Between shots, we vary the distance to the board, tilt it up, down, left and right, and rotate it in its own plane, while keeping the whole pattern inside the frame. Every inner corner must be visible in every photograph, and the images must be sharp and free of glare and shadows across the pattern.

The reason for this variety will become clear in the next section: each viewpoint gives us a different plane in space, and it is the collection of these different planes that makes the intrinsics observable at all.

## Calibration Math

Let us now state the problem precisely. For each photograph $i$, and each inner corner $j$ on the board, we know the 3D point $P_j$ in board coordinates, and we can measure its 2D projection $p_{ij} = (u_{ij}, v_{ij})$ in pixels. What we do not know is the intrinsic matrix

$$
\mathbf{K} =
\begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix},
$$

the distortion coefficients of the lens, and the pose $$(\mathbf{R}_i, \mathbf{t}_i)$$ of the board relative to the camera in each photograph. Calibration is the process of estimating all of these unknowns from the known correspondences $P_j \leftrightarrow p_{ij}$. In other words, it is the projection problem of our earlier post, run in reverse.

The classical solution is due to Zhang. Because all our board points lie on the plane $Z = 0$, the projection of the board into one image is a **homography** $\mathbf{H}$, a $3 \times 3$ matrix defined up to scale:

$$
s
\begin{bmatrix} u \\ v \\ 1 \end{bmatrix}
=
\mathbf{K}
\begin{bmatrix} \mathbf{r}_1 & \mathbf{r}_2 & \mathbf{t} \end{bmatrix}
\begin{bmatrix} X \\ Y \\ 1 \end{bmatrix}
=
\mathbf{H}
\begin{bmatrix} X \\ Y \\ 1 \end{bmatrix},
$$

where $\mathbf{r}_1$ and $\mathbf{r}_2$ are the first two columns of the rotation $\mathbf{R}$. Each photograph therefore gives us one homography, which we can estimate directly from the corner correspondences. Writing $\mathbf{B} = \mathbf{K}^{-\top}\mathbf{K}^{-1}$, the orthonormality of $\mathbf{r}_1$ and $\mathbf{r}_2$ imposes two constraints on $\mathbf{B}$ per photograph:

$$
\mathbf{h}_1^{\top} \mathbf{B}\, \mathbf{h}_2 = 0,
\qquad
\mathbf{h}_1^{\top} \mathbf{B}\, \mathbf{h}_1 = \mathbf{h}_2^{\top} \mathbf{B}\, \mathbf{h}_2,
$$

where $\mathbf{h}_1, \mathbf{h}_2, \mathbf{h}_3$ are the columns of $\mathbf{H}$. Since $\mathbf{B}$ is symmetric and defined up to scale, it has five degrees of freedom, so three or more photographs are enough to determine it - and from $\mathbf{B}$ we can extract $f_x$, $f_y$, $c_x$ and $c_y$. This is why we photograph the board from many different tilts: a single fronto-parallel view would leave the constraints underdetermined.

An ideal pinhole camera, however, is not a real phone camera. The lens bends the rays, so points are displaced from their ideal projections by **radial and tangential distortion**. OpenCV models this with five coefficients $(k_1, k_2, p_1, p_2, k_3)$, applied to the normalised image coordinates $(x_c, y_c) = (X_c/Z_c, Y_c/Z_c)$ with $r^2 = x_c^2 + y_c^2$:

$$
\begin{aligned}
x_d &= x_c\,(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + \big[\,2 p_1 x_c y_c + p_2\,(r^2 + 2x_c^2)\,\big], \\
y_d &= y_c\,(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + \big[\,p_1\,(r^2 + 2y_c^2) + 2 p_2 x_c y_c\,\big].
\end{aligned}
$$

Finally, all of these quantities - the intrinsics, the distortion, and every photograph's pose - are refined together by non-linear least squares, minimising the **reprojection error**, which is the distance between a board point projected into the image and the corner actually detected there:

$$
E = \sum_{i,j} \left\| p_{ij} - \hat{p}\big(\mathbf{K}, \text{distortion}, \mathbf{R}_i, \mathbf{t}_i, P_j\big) \right\|^2 .
$$

The RMS reprojection error, $\sqrt{E/N}$, then tells us how well the fitted camera explains the observed corners. This minimisation is exactly what OpenCV's `calibrateCameraExtended` performs for us.

## Calibration Code

### Checking the images

Before calibrating, we load all the photographs and confirm that they share a single resolution - otherwise there is no single $\mathbf{K}$ to find, and OpenCV will (rightly) refuse to proceed:

```python
import os, glob
import cv2
import numpy as np

IMG_DIR = "calib_images"

paths = sorted(
    p for p in glob.glob(os.path.join(IMG_DIR, "*"))
    if p.lower().endswith((".jpg", ".jpeg", ".png"))
)
print("Found", len(paths), "images\n")

sizes = {}
for p in paths:
    img = cv2.imread(p)
    ch, cw = img.shape[:2]
    sizes.setdefault((cw, ch), []).append(os.path.basename(p))

print("Distinct sizes as OpenCV loads them:")
for s, names in sorted(sizes.items()):
    print(f"  {s[0]}x{s[1]}  ->  {len(names)} images")
```

For our photographs, the check passes cleanly: 24 images, all $3072 \times 4080$.

### Detecting the corners

Next, we detect the 54 inner corners in each image. Two details are worth drawing attention to. First, detection is performed on a half-size copy, which is faster and more robust on 12-megapixel images; the detected corners are then mapped back to full-resolution pixel coordinates. Second, the corner positions are refined to sub-pixel accuracy on the full-resolution grayscale image with `cornerSubPix` - the calibration can be no better than the corners it is fed, so this refinement matters.

```python
PATTERN = (6, 9)      # inner corners: 6 across, 9 down
SCALE = 0.5           # detect on a half-size copy (faster, more robust on 12 MP images)
flags = cv2.CALIB_CB_ADAPTIVE_THRESH + cv2.CALIB_CB_NORMALIZE_IMAGE
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)

# Board corners in 3D, in units of ONE SQUARE: (0,0,0), (1,0,0), ... (5,8,0).
# We multiply by the real square size later; it only affects the translation scale.
objp = np.zeros((PATTERN[0] * PATTERN[1], 3), np.float32)
objp[:, :2] = np.mgrid[0:PATTERN[0], 0:PATTERN[1]].T.reshape(-1, 2)

ok_paths, objpoints, imgpoints = [], [], []

for p in paths:
    name = os.path.basename(p)
    img = cv2.imread(p)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    small = cv2.resize(gray, None, fx=SCALE, fy=SCALE,
                       interpolation=cv2.INTER_AREA)

    found, c = cv2.findChessboardCorners(small, PATTERN, flags)
    if not found:
        print(f"{name:28s} NOT FOUND")
        continue

    # map corners back to full-resolution pixel coordinates (pixel-centre convention)
    c0 = ((c + 0.5) / SCALE - 0.5).astype(np.float32)
    # refine to sub-pixel accuracy on the full-resolution image
    c1 = cv2.cornerSubPix(gray, c0.copy(), (15, 15), (-1, -1), criteria)

    shift = np.linalg.norm((c1 - c0).reshape(-1, 2), axis=1).mean()
    print(f"{name:28s} found 54 corners   mean sub-pixel shift {shift:.2f} px")

    ok_paths.append(p)
    objpoints.append(objp)
    imgpoints.append(c1)

print(f"\nDetected in {len(ok_paths)} of {len(paths)} images")
```

All 54 corners were found in all 24 images, and the sub-pixel refinement moved them by only 0.14 to 0.29 pixels (about 0.17 pixels on average) - a reassuring sign that the pattern was sharp and evenly lit.

<!-- IMAGE (to add): one calibration photograph with the detected inner corners drawn on it. -->


### Solving for $K$

With the board points scaled by the measured square size, we hand everything to OpenCV:

```python
SQUARE_MM = 22.50     # measured square size (does not change K)

obj_mm = [o * SQUARE_MM for o in objpoints]
(rms, K, dist, rvecs, tvecs,
 std_int, std_ext, per_view) = cv2.calibrateCameraExtended(
    obj_mm, imgpoints, (w, h), None, None)

names = ["fx", "fy", "cx", "cy", "k1", "k2", "p1", "p2", "k3"]
vals = [K[0, 0], K[1, 1], K[0, 2], K[1, 2], *dist.ravel()[:5]]
print(f"RMS reprojection error: {rms:.3f} px\n")
for n, v, s in zip(names, vals, std_int.ravel()[:9]):
    print(f"{n:3s} = {v:12.4f}   +/- {s:.4f}")

print(f"\nPrincipal point offset from image centre: dx = {K[0,2]-w/2:+.1f} px, dy = {K[1,2]-h/2:+.1f} px")
print(f"fx/fy = {K[0,0]/K[1,1]:.4f}")
print(f"Horizontal field of view: {np.degrees(2*np.arctan(w/(2*K[0,0]))):.1f} deg")
```

## The Result

The calibration of our phone camera, at $3072 \times 4080$, gives:

| Parameter | Value | Std. deviation |
|---|---:|---:|
| $f_x$ | 3325.29 | $\pm$ 8.16 |
| $f_y$ | 3341.38 | $\pm$ 8.15 |
| $c_x$ | 1564.34 | $\pm$ 2.90 |
| $c_y$ | 2044.88 | $\pm$ 2.75 |
| $k_1$ | 0.2705 | $\pm$ 0.0057 |
| $k_2$ | -1.0071 | $\pm$ 0.0653 |
| $p_1$ | -0.0012 | $\pm$ 0.0004 |
| $p_2$ | 0.0026 | $\pm$ 0.0004 |
| $k_3$ | 0.4765 | $\pm$ 0.2195 |

That is, the intrinsic matrix is

$$
\mathbf{K} =
\begin{bmatrix}
3325.29 & 0 & 1564.34 \\
0 & 3341.38 & 2044.88 \\
0 & 0 & 1
\end{bmatrix},
\qquad
\text{RMS reprojection error} = 0.804 \text{ px}.
$$

The overall RMS reprojection error is 0.804 pixels - sub-pixel, on a 12.5-megapixel image - and the per-image errors range from 0.64 to 1.22 pixels, so no single photograph dominates or contradicts the fit.

The ratio $f_x / f_y = 0.9952$ is very close to 1, as it should be: the pixels of a phone sensor are square, so the focal length in horizontal and vertical pixels ought to match. The principal point sits at $(1564.34, 2044.88)$, only about $(+28.3, +4.9)$ pixels away from the image centre $(1536, 2040)$. Finally, the horizontal field of view implied by $f_x$ is $49.6^\circ$, which is in line with a typical phone main camera.


$\mathbf{K}$ is valid only for the configuration in which it was measured: this phone camera, at $3072 \times 4080$, with zoom off and focus locked. If the images are later resized by a factor $s$, then $f_x$, $f_y$, $c_x$ and $c_y$ simply scale by the same factor - but if the resolution, crop, or lens changes, the camera must be calibrated again.

The full notebook used for this post, including the corner detection, and calibration code above, is available on [GitHub](https://github.com/MachineSight/Mobile-Phone-Camera-Calibration).

We have come a long way from a sheet of paper taped to a board, as we recovered the intrinsic matrix of a mobile phone camera, together with its lens distortion, by running the projection model of our earlier post in reverse. With $\mathbf{K}$ in hand, every pixel of this phone's images now corresponds to a known ray in space, which is precisely the foundation that 3D reconstruction stands on. In a future post, we will build on these intrinsics. I hope you enjoyed reading!

### Useful Resources

1. Zichao Zhang (2000). *A Flexible New Technique for Camera Calibration*. IEEE Transactions on Pattern Analysis and Machine Intelligence.
2. Richard Hartley and Andrew Zisserman (2003). *Multiple View Geometry in Computer Vision*.
