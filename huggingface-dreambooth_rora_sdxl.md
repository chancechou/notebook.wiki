sudo apt-get update<br>
sudo apt install wget;sudo apt install nano;sudo apt install screen;sudo apt install git-all;sudo apt install zip;sudo apt install curl;sudo apt install ifstat<br>

chmod +x clash
screen -S clash ./clash -d .
export http_proxy=http://127.0.0.1:7890;export https_proxy=http://127.0.0.1:7890
 

##安装python
sudo apt install python3.10 python3.10-venv python3.10-dev
	###解决：
	Command ‘python’ not found！解决Ubantu20 python 是 python3
	sudo apt install python-is-python3
	###可还原：
	sudo apt remove python-is-python3
	##安装pip
	sudo apt install python3-pip



git clone https://github.com/huggingface/diffusers
cd diffusers
#注意加权限sudo
sudo pip install -e .

      pip._vendor.urllib3.exceptions.ReadTimeoutError: HTTPSConnectionPool(host='files.pythonhosted.org', port=443): Read timed out.
      [end of output]
可以加指定源
sudo pip install -e . -i https://pypi.doubanio.com/simple


pip install -r requirements_sdxl.txt
accelerate config default

* ImportError: libcudnn.so.8: cannot open shared object file: No such file or directory<br>
`conda install -c nvidia cudnn`

* ImportError: libnccl.so.2: cannot open shared object file: No such file or directory<br>
`sudo apt install libnccl2`

* TypeError: LoraConfig.__init__() got an unexpected keyword argument 'use_dora'<br>
`pip uninstall peft`<br>
`pip install peft`<br>

* ClobberError: This transaction has incompatible packages due to a shared path.<br>
Try doing `conda clean --all` before running this command.<be>




