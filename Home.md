Setup:
```
git clone https://github.com/dborca/tomato
cd tomato
export PATH=`pwd`/tools/brcm/hndtools-mipsel-linux/bin:`pwd`/tools/brcm/hndtools-mipsel-uclibc/bin:$PATH
```
Build RT firmware:
```
git checkout lycopene
cd release/src-rt && make V1="RT-" V2="-131.1" r2y
```
Build RT-N firmware:
```
git checkout lycopene-RT-AC
cd release/src-rt && make V1="RT-N-" V2="-131.1" r2y
```
Build RT-AC firmware:
```
git checkout lycopene-RT-AC
cd release/src-rt-6.x && make V1="RT-AC-" V2="-131.1" r2y
```
