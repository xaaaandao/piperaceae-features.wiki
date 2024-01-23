# To run surf_lbp.py

```
$ git clone https://github.com/opencv/opencv.git -b 4.8.0 --single-branch 
$ git clone https://github.com/opencv/opencv_contrib.git -b 4.8.0 --single-branch
$ cd opencv && mkdir build && cd build
$ cmake   -D CMAKE_BUILD_TYPE=RELEASE \
        -D OPENCV_EXTRA_MODULES_PATH=/home/xandao/opencv/opencv_contrib/modules \
        -D PYTHON3_EXECUTABLE=/home/xandao/miniconda3/bin/python3.11 \
        -D PYTHON3_LIBRARY=/home/xandao/miniconda3/lib/libpython3.11 \
        -D PYTHON3_INCLUDE_DIR=/home/xandao/miniconda3/include/python3.11 \
        -D PYTHON3_PACKAGES_PATH=/home/xandao/miniconda3/lib/python3.11/site-packages \
        -D BUILD_opencv_python2=OFF \
        -D BUILD_opencv_python3=ON \
        -D INSTALL_PYTHON_EXAMPLES=OFF \
        -D INSTALL_C_EXAMPLES=OFF \
        -D OPENCV_ENABLE_NONFREE=ON \
        -D BUILD_EXAMPLES=OFF ..
$ make -j$(nproc)
$ sudo make install
```
obs: don't forget replace ```/home/xandao/```