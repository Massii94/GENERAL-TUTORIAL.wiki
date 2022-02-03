if you get the error bellow:
```
ImportError: /home/jetson/.local/lib/python3.7/site-packages/_dlib_pybind11.cpython-37m-aarch64-linux-gnu.so: undefined symbol: png_riffle_palette_neon
```

do:
```
The fix is adding the cuDNNv8 new API support.
And it is available in the newest dlib-19.21 release in Aug 8.

So you can build it from source directly:

Install dependencies
$ sudo apt-get install python3-pip
$ sudo apt-get install libjpeg-dev
Build dlib from source
$ wget http://dlib.net/files/dlib-19.21.tar.bz2
$ tar jxvf dlib-19.21.tar.bz2
$ cd dlib-19.21/
$ mkdir build
$ cd build/
$ cmake ..
$ cmake --build .
$ cd ../
$ sudo python3 setup.py install
$ sudo pip3 install face_recognition
```

references:
```
https://forums.developer.nvidia.com/t/simple-accelerated-face-recognition/142679/3
```