Starting from Ubuntu 22.04, Nvidia driver=525.105.17

Setup hyena-dna environment
```
conda create -n hyena python=3.10
conda activate hyena
conda install -c "nvidia/label/cuda-11.7.0" cuda-toolkit
pip install torch==1.13.0+cu117 torchvision==0.14.0+cu117 torchaudio==0.13.0 --extra-index-url https://download.pytorch.org/whl/cu117

# inside hyena-dna repo
pip install -r requirements.txt

git submodule update --init
cd flash-attention
git submodule update --init
pip install --no-build-isolation -e . # no build isolation so that pytorch inside the conda environment can be found

# from inside flash-attention/
cd csrc/layer_norm && pip install .
```
