* [FPGA coprocessing for C/C++ programmers](http://xillybus.com/tutorials/vivado-hls-c-fpga-howto-1)
* [Getting started with Xillybus on a Linux host](http://xillybus.com/downloads/doc/xillybus_getting_started_linux.pdf)
* [Getting started with Xillinux for Zynq-7000 EPP](http://xillybus.com/downloads/doc/xillybus_getting_started_zynq.pdf)
* [Xillybus FPGA designer’s guide](http://xillybus.com/downloads/doc/xillybus_fpga_api.pdf)
* [Basic Outline of SqueezNet](https://florianbordes.wordpress.com/2016/04/04/cats-vs-dogs-9-squeezenet/)

[PROJECT PROPOSAL GUIDELINES](https://internal.ece.toronto.edu/ece496.1718/pages/guides/ProjectProposalGuidelines.pdf)

### Classification execution sample copypasta
./build/examples/cpp_classification/classification.bin ../SqueezeNet/SqueezeNet_v1.1/deploy.prototxt ../SqueezeNet/SqueezeNet_v1.1/squeezenet_v1.1.caffemodel /root/repos/caffe/data/ilsvrc12/imagenet_mean.binaryproto /root/repos/caffe/data/ilsvrc12/synset_words.txt examples/images/cat.jpg

