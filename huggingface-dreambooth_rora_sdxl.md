* ImportError: libcudnn.so.8: cannot open shared object file: No such file or directory<br>
`conda install -c nvidia cudnn`

* ImportError: libnccl.so.2: cannot open shared object file: No such file or directory<br>
`sudo apt install libnccl2`

* TypeError: LoraConfig.__init__() got an unexpected keyword argument 'use_dora'<br>
`pip uninstall peft`<br>
`pip install peft`<br>

* ClobberError: This transaction has incompatible packages due to a shared path.<br>
Try doing `conda clean --all` before running this command.<be>
