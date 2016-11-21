## Experimental setting:
- Training batch size: 32 (weak scaling)
- Iterations: 4000 per GPU 
- System: Intel(R) Xeon(R) CPU E5-2650 v4 @ 2.20GHz x 12 Cores, 8 X GeForce GTX Titan X, CUDA Driver: 367. 57, CUDA - Toolkit 8.0, cuDNN 5.0
- Tensorflow: 0.11.0rc2
- CNTK 2.0 beta, 1-bit SDG

## Scalability results:

![](https://github.com/zhanminj/DLInfrastructure/blob/master/images/resnet-18-cntk-vs-tf.png)

### From the graph, we have the following findings: 
1. CNTK shows better performance than TF on ResNet-18, say, 23% higher throughput with a single GPU.
2. Both CNTK and TF scales, with CNTK scales better with more GPUs. In particular, with 8 GPUs, the throughput of CNTK is 41% higher than TF.
3. TF’s performance might have been improved since r0.10. In our setting, the performance difference between TF and CNTK is smaller than the results reported by NVidia who used TF r0.10 for testing. I attach the NVidia’s results for your ease of comparison. 

![](https://github.com/zhanminj/DLInfrastructure/blob/master/images/resnet-18-cntk-vs-tf-nvidia-results.png)
 
