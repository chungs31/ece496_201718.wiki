# (1) Initial Entry 1/22/2018
## Summary
| Network        | Zedboard | RPi 3 | Speedup |
| ------------- |:-------------:| -----:| -----:|
| SqueezeNet v1.1      | 2.099s | 1.214s | 1.73 |

## Logs
Classification benchmark of 5000 images was run using a pretrained SqueezeNet neural network on two different platforms. Results are shown below.

**Zedboard**

percentage of images classified as the topOne out of all classified images is ----- 48.94%
percentage of images classified as the topFive out of all classified images is ---- 63.14%
average real time of classifying an image over 5000 images is ------------------------ 2.099 seconds
average user time of classifying an image over 5000 images is ------------------------ 1.606 seconds
average sys time of classifying an image over 5000 images is ------------------------- .483 seconds


**RPi 3**

percentage of images classified as the topOne out of all classified images is ----- 48.90%
percentage of images classified as the topFive out of all classified images is ---- 63.12%
average real time of classifying an image over 5000 images is ------------------------ 1.214 seconds
average user time of classifying an image over 5000 images is ------------------------ 1.107 seconds
average sys time of classifying an image over 5000 images is ------------------------- .096 seconds