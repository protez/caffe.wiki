## Troubles

### cuDNN v3

Even with this script, it's totally frustrating working with the hardware-sensitive CUDA/cuDNN stuff. Anyway, you can't build the latest Caffe with this script, as it uses cuDNN v3 data structures. Replace the above cuDNN v2 to v3.