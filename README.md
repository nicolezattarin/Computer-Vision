<p align="center">
  <img src="assets/cover.png" alt="Cover: a camera lens and three processed versions of the same landscape" width="100%" />
</p>

# Computer Vision

Image processing projects in C++ with OpenCV. They follow the [Computer Vision course](https://didattica.unipd.it/off/2020/LM/IN/IN2371/004PD/INP9087844/N0) at the University of Padova, from the first steps with the library to feature matching.

| Project | Topic |
| --- | --- |
| [`segmenting_threshold`](segmenting_threshold) | [Segmentation by colour](#segmentation-by-colour) |
| [`histogram_qualization`](histogram_qualization) | [Histogram equalization](#histogram-equalization) |
| [`filtering`](filtering) | [Median, Gaussian and bilateral filters](#filters) |
| [`edge_detection`](edge_detection) | [Edges, lines and circles](#edges-lines-and-circles) |
| [`mosaicing`](mosaicing) | [Rebuilding an image from its pieces](#mosaicing) |

## Build and run

You need a C++11 compiler, OpenCV 4 and `pkg-config`. Each folder is a separate project:

```bash
git clone https://github.com/nicolezattarin/Computer-Vision.git
cd Computer-Vision/segmenting_threshold
make
./main roma.jpeg 50 50 50
```

The arguments of each program are listed in its section.

## Segmentation by colour

This program recolours the parts of an image that look similar to a point you choose:

1. It opens the image in a window and waits for a click.
2. It computes the mean colour of the 9x9 pixels around the click.
3. It selects all the pixels close to that colour, using one threshold per channel.
4. It paints them with a new colour, BGR = (37, 201, 92).

```bash
./main <image> <threshold B> <threshold G> <threshold R>
```

<p align="center">
  <img src="segmenting_threshold/roma.jpeg" alt="Original photo" width="400" />
  <img src="segmenting_threshold/seg_roma.jpeg" alt="Photo after segmentation" width="400" />
</p>
<p align="center"><em>Original image and result with thresholds 50 50 50.</em></p>

## Histogram equalization

This program improves the contrast of an image in two ways. In RGB it equalizes the three channels separately. In HSV it equalizes only the last channel, the brightness. It also plots the histograms and saves the results.

```bash
./main <image> <output folder>
```

<p align="center">
  <img src="histogram_qualization/barbecue.png" alt="Original photo" width="270" />
  <img src="histogram_qualization/results/eq_image_RGB.png" alt="Photo after equalization in RGB" width="270" />
  <img src="histogram_qualization/results/eq_image_BGR2HSV.png" alt="Photo after equalization in HSV" width="270" />
</p>
<p align="center"><em>Original image, RGB equalization, HSV equalization.</em></p>

## Filters

This program applies median, Gaussian and bilateral filters. You can tune their parameters with trackbars while the image is open.

```bash
./main <image> <output folder>
```

<p align="center">
  <img src="filtering/results/median.png" alt="Median filter" width="270" />
  <img src="filtering/results/gaussian.png" alt="Gaussian filter" width="270" />
  <img src="filtering/results/bilateral.png" alt="Bilateral filter" width="270" />
</p>
<p align="center"><em>Median, Gaussian and bilateral filter.</em></p>

## Edges, lines and circles

This program finds edges with the Canny detector, then uses them to find lines and circles with the Hough transform. You can tune the Canny parameters by hand or read them from a file.

```bash
./main <image> <parameters file> <tune: 0 or 1> <save: 0 or 1>
```

For example, `./main images/road2.png params/params_road2.txt 0 1`.

<p align="center">
  <img src="edge_detection/images/road2.png" alt="Original photo of a road" width="400" />
  <img src="edge_detection/results/edgeMap_road2.png" alt="Edges found by Canny" width="400" />
</p>
<p align="center">
  <img src="edge_detection/results/Circles_road2.png" alt="Circle found on a road sign" width="500" />
</p>
<p align="center"><em>Original image, edges, detected circles.</em></p>

The method is described in the [report](edge_detection/report/nicole_zattarin_lab3.pdf).

## Mosaicing

This program puts back together an image that was cut into overlapping pieces, which may also be rotated, scaled, noisy or lit differently. It finds keypoints in each piece, matches them between neighbouring pieces, and uses RANSAC to discard the wrong matches.

```bash
./main <folder with the pieces>
```

For example, `./main lab/RT4`.

## License

Released under the [GNU General Public License](LICENSE).
