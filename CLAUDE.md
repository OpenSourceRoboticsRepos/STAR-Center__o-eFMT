# CLAUDE.md

## What this is

o-eFMT (Jiang, Li, Cao, Schwertfeger, "Optimizing the Extended Fourier Mellin Transformation Algorithm", IROS 2023,
arXiv 2307.10015): visual odometry for a down-looking camera. Each image pair is registered by phase correlation, first
rotation and zoom, then translation. Energy vectors of three consecutive frames are pattern-matched to keep the scale
consistent when several depth planes are visible, and Ceres closes the 0-1-2 loop. C++14, no ROS, CPU only.

## Layout

- `src/image_main.cpp` - the only executable: `image_main <data_dir> <out_dir> [first] [last]`.
- `src/image_registration.cpp` - registration, pattern matching. `src/image_dft.cpp` - FFTW, phase correlation, energy
  vectors. `src/image_transforms.cpp` - log-polar and polar maps, warps. `src/optimizer.cpp` - Ceres loop closure.
- `dataset/circle_dataset` (200 images), `dataset/8_dataset` (300 images) - the paper's simulated sequences (Table II),
  512 x 512, without ground truth.

## Build / run (upstream)

```bash
mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=Release .. && make
./image_main ../dataset/circle_dataset output      # output/ must exist; logs go to ./log
```

Needs OpenCV 4.2, Eigen, Ceres, FFTW3, and spdlog (not in the README).

Outputs, one line per image (`dx dy dz theta scale`, pixels and radians, relative to the previous image):
`tf_base.txt` before the optimisation, `tf_opt.txt` after it. The program does not write a trajectory.

## Things to know

- The `scale` column of `tf_opt.txt` is a pattern-matching index (`optimizer.cpp`, `tf12.scale = opt_vars[2]`), not a zoom.
- `theta` in `tf_opt.txt` drifts, also when the camera does not rotate. `getScaleRotation` returns `row_sigma` in degrees,
  `registerImage01/02` store it as `sigma_theta`, and the optimiser uses it to bound `theta`, which is in radians.
- `scaleInterpolateVec` leaves the end of its output unset after `resize`, and `PatternMatching_scale` sums into an
  uninitialised `err_sum`; `tf_opt.txt` can differ slightly between runs.

## Docker (replication)

- `Dockerfile` (`ubuntu:20.04`, OpenCV 4.2): builds `image_main` unmodified; runs as user `demo`.
- `docker/run_demo.py`: runs the sequences, chains the output into a path and prints the trajectory error next to the
  paper's Tables I and II. The real flight runs too when `ShanghaiTech_Campus` is mounted at `/data/campus`. `OEFMT_OUT`
  sets the output folder. Exit code 1 and `RESULT: FAIL` when a mean error is not within 20 % (or 0.3 m) of the paper.
- `docker/reference/`: ground truth and the authors' curves, read from the paper's Fig. 7 (see its README).
- The judged row chains `theta` and fails. The row "theta ignored" adds up `dx, dy` only.

```bash
docker build -t oefmt .
docker run --rm oefmt
docker run --rm -v <data>/ShanghaiTech_Campus:/data/campus:ro oefmt
```
