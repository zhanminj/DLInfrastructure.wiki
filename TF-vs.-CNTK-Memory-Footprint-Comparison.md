Settings:
GeForce GTX Titan X, CUDA Driver: 367. 57, CUDA Toolkit 8.0, cuDNN 5.0
CNTK 2.0 beta, 1-bit SDG

Single GPU max memory: 12GiB. 


Raw results: 

|batch size	| CNTK Mem Footprint (MiB)	| TF Mem Footprint (MiB)
| ------------- |:-------------:| -----:|
|1	|473	|4343
|2	|510	|4343
|4	|797	 |4343
|8	|1061	 |4343
|16	|1579	|4343
|32	|2479	|4343
|64	|4555	|4343
|128	|9220	|8695
|256	|Exception	|8951
|512	|Exception	|Exception


The results show that:

1. The memory usage increases along with the batch size. The memory usage growth is almost linear, and with bigger batch sizes such as 32, 64, and 128, the memory usage growth is roughly 2X. This is expected as with smaller batch sizes, there are fewer intermediate results to be preserved for weight updates in a backward pass of each iteration. 

2. CNTK runs out of memory when the batch size increases to 256. This makes sense as with 128 batch size, the memory consumption is already 9220/12000. If the growth  of memory usage continues to be linear, then 12GiB cannot serve batch size of 128. 

3. With multiple GPUs, the memory usage on each GPU is fairly close (e.g., +/- 1%). This makes sense in our setting because each GPU processes the same total amount of samples using the same network and the same batch size.

4. TF eats up 4343MiB memory when the batch size is less or equal to 64. When the batch size increases to 128 and 256, the memory usage is always around 8695~8951 MiB. This is presumably because (1) TF uses a static memory allocator, or (2) TF uses a particular memory optimization. 

5. With a larger batch size (e.g., 64 or 128), TF uses more memory than CNTK. With a smaller batch size (e.g., <=32), TF uses more memory than CNTK.

6. TF can run ResNet-18 with a batch size of 256, while CNTK runs out of memory with a batch size of 256. 

