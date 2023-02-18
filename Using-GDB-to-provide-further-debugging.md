How to use GDB to capture further debugging for Open5GS

```
$ git clone https://github.com/open5gs/open5gs
$ cd open5gs
$ git checkout v2.4.8
$ meson build --prefix=`pwd`/install
$ cd build
$ ninja install
```
And then, run the process using GDB.

```
$ gdb ./src/amf/open5gs-pcrf
...
```
