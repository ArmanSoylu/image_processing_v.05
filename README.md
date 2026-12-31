# Image processing in C#, full version

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white) ![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6)

A Windows Forms app with more than 25 classic image operations. The algorithms are written by hand, pixel by pixel, without an image processing library.

> **This is the more complete version**, even though its number is lower. [`image_processing_v.1.0`](https://github.com/ArmanSoylu/image_processing_v.1.0) contains only the basic color operations.

## Operations

| Group | Operations |
|---|---|
| Color and point | Grayscale, red / green / blue channel, negative, brightness, thresholding |
| Contrast and histogram | Contrast, contrast stretching, histogram, histogram equalization |
| Smoothing | Mean, median, Gaussian (5×5) |
| Edges and sharpening | Sobel, Prewitt, gradient, Laplacian, convolution, sharpening |
| Geometry | Rotation, mirroring, zoom, moving, perspective correction with four points |
| Morphology | Dilation, erosion, opening, closing |

## Evaluation

- **Works well:** every filter is readable from start to finish, which makes the project good for learning how the operations work inside.
- **Slow on large images:** `GetPixel` and `SetPixel` are called for every pixel. `LockBits` would be many times faster.
- **Some filters read their own output.** The Gaussian filter writes into the image it is still reading from, so already smoothed pixels affect their neighbors. A second bitmap for the result fixes this.
- **Hard to test:** all operations are in the button handlers of `Form1.cs`. Moving them into their own class would separate the algorithms from the interface.

## Run it

Requires Windows and the .NET 5 SDK or newer.

1. Save a test image as `D:\Lenna.png`. The path is fixed in the code; to use another one, replace it in `image processing/Form1.cs`.
2. Open `image processing.sln` in Visual Studio and press `F5`.

The labels in the interface are partly in Turkish.
