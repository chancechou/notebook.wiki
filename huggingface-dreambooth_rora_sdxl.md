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
先查touch cuda版本，再找cuda对应的 cudnn版本
`conda install -c nvidia cudnn`

          官网下载地址  https://developer.nvidia.com/rdp/cudnn-archive
	2、打开网址：https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html 用作参考
	3、重命名：mv dash.deb  cudnn-local-repo-ubuntu2204-8.9.7.29_1.0-1_amd64.deb 
	4：依次敲以下命令：
		sudo dpkg -i cudnn-local-repo-ubuntu2204-8.9.7.29_1.0-1_amd64.deb
		sudo cp /var/cudnn-local-repo-*/cudnn-local-*-keyring.gpg /usr/share/keyrings/
		sudo apt-get update
		sudo apt-cache madison libcudnn8
		sudo apt-get install libcudnn8=8.9.7.29-1+cuda12.2


* ImportError: libnccl.so.2: cannot open shared object file: No such file or directory<br>
`sudo apt install libnccl2`

* TypeError: LoraConfig.__init__() got an unexpected keyword argument 'use_dora'<br>
`pip uninstall peft`<br>
`pip install peft`<br>
`pip install peft==0.11.1`<br>


* ClobberError: This transaction has incompatible packages due to a shared path.<br>
Try doing `conda clean --all` before running this command.<be>




