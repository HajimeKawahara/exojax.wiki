```sh
RuntimeError: Unimplemented: DNN library is not found.
```

cuDNN is not properly installed.


### 

```sh
2021-08-15 12:24:35.915836: E external/org_tensorflow/tensorflow/stream_executor/cuda/cuda_dnn.cc:358] Loaded runtime CuDNN library: 7.5.0 but source was compiled with: 7.6.5. 
```

Downloaded and performed 
```sh
tar xvfz cudnn-10.1-linux-x64-v7.6.5.32.tgz
sudo cp cuda/lib64/libcudnn* /usr/local/cuda/targets/x86_64-linux/lib/
sudo cp cuda/include/cudnn*.h /usr/local/cuda/include
sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64
sudo chmod a+r /usr/local/cuda/include/cudnn*.h /usr/local/cuda/lib64/libcudnn*
```