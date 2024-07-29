CUDA Setup failed despite CUDA being available. Please run the following command to get more information:
python -m bitsandbytes
do:
pip3 install cudart cuda-python=12.1.0
pip uninstall bitsandbytes
export BNB_CUDA_VERSION=124
pip install bitsandbytes

