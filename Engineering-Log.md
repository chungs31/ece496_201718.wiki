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

# (2) First Successful FPGA Acceleration on all ConvLayers 2/7/2018

0.2763 - "n02123045 tabby, tabby cat"  
0.2673 - "n02123159 tiger cat"  
0.1766 - "n02119789 kit fox, Vulpes macrotis"  
0.0827 - "n02124075 Egyptian cat"  
0.0777 - "n02085620 Chihuahua"  
10.73user 11.31system 0:25.32elapsed   
87%CPU (0avgtext+0avgdata 917616maxresident)k  
