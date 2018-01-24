### Loading compiled bitstream

1. cd /mnt/system - If this folder is empty, it needs to be mounted. 
2. sudo mount /dev/mmcblk0p1/ /mnt/system
3. Store bitstream as "xillydemo.bit"
4. sudo reboot

**!!! DO NOT modify boot.bin, devicetree.dtb, uImage !!!**

### Understanding convolution GEMM from deploy.txt

First layer is input -> sets shape of the input (cropping the image to a static size)
   input_param { shape: { dim: 10 dim: 3 dim: 227 dim: 227 } }
   shape(n, k, w, h)
   - n (number) = batch size of the data (sampling set from the training data for approximating the gradient)
   - k (channel) = channel size (for RGB, k = 3)
   - h (height)
   - w (width)

   first convolution: matrix multiplication does M = 64, K = 27, N = 12769 or (64, 27) x (27, 12769)
   - M = # of patches/filters (set in deploy.txt)
   - K = filter size (set in deploy.txt, with k = 3 K = 3x3x3 = 27)
   - N = # of kernels (find output width and output height and multiply)
     - output width = (width - filter width + 2*padding)/stride + 1
     - output height = (height - filter height + 2*padding)/stride + 1

### Structure of SqueezeNet Layers

What are the layers in SqueezeNet doing (from top to bottom)
* note each convolution seems to do an additional forward bias convolution even though we do not define a bias value

input image

Layer 1
- Convolution / ReLU / Pooling (convolution -> add nonlinearity -> downsample)

Layer 2
- Squeeze Conv/ReLU (same kernel size, but lower the depth of the output)
- Split image into 2 "blobs"
  * 1 blob does 1x1 expand Conv/ReLU (raising the depth of the output)
  * 1 blob does 3x3 (+1 padding) expand Conv/ReLU (raising the depth of the output)
- Concat the 2 blobs back into 1 blob (combines the depths)

Layer 3
- Same as Layer 2
- Pool (downsample the image or reduce the size of the image by taking max activations within 3x3 regions)

Layer 4
- Same as Layer 2

Layer 5
- Same as Layer 3

Layer 6
- Same as Layer 2

Layer 7
- Same as Layer 3 without the Pool (I assume so SqueezeNet does not downsample too much such that the image is tiny)

Layer 8
- Same as Layer 2

Layer 9
- Same as Layer 3 without the Pool (I assume so SqueezeNet does not downsample too much such that the image is tiny)
- Dropout (randomly drop units along with their connections. during training only)

Layer 10
- Convolution / ReLU / Pooling (convolution -> add nonlinearity -> downsample)
- Softmax (takes the activations and uses a method to change the values into probabilistic values (0 <= p <= 1)
  * computes the maximal value of the input vector
  * subtract the maximal value from all elements in the vector (all values non-positive)
  * exponents all values (all values <= 1)
  * sum the exponents
  * divide (scale) all exponented values by the sum
 
output image