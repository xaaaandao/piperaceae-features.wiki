# To run piperaceae-features are necessaries:

* python 3.6
* opencv-python==4.2.0.32
* opencv-contrib-python==4.2.0.32


# I recommended the use of [**miniconda**](https://docs.conda.io/projects/miniconda/en/latest/)

```
$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
$ sh Miniconda3-latest-Linux-x86_64.sh
$ conda create --name opencv python=3.6 && conda activate opencv
$ pip install opencv-python==4.2.0.32 && opencv-contrib-python==4.2.0.32 scikit-image pandas click
```