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