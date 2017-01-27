#Building llvm-3.8.1 for x64

Prerequsities
```
$ sudo apt-get build-dep llvm-toolchain-3.6
```
Prepare source directory
```
$ mkdir $HOME/llvm
$ cd $HOME/llvm
$ wget http://releases.llvm.org/3.8.0/llvm-3.8.1.src.tar.xz
$ wget http://releases.llvm.org/3.8.0/cfe-3.8.1.src.tar.xz
$ wget http://releases.llvm.org/3.8.0/lldb-3.8.1.src.tar.xz
$ tar xJf llvm-3.8.1.src.tar.xz
$ cd llvm-3.8.1.src/tools
$ tar xJf ../../cfe-3.8.1.src.tar.xz
$ tar xJf ../../lldb-3.8.1.src.tar.xz
```
Apply TLS patch for ARM
(https://github.com/dotnet/coreclr/blob/master/Documentation/building/linux-instructions.md#how-to-enable--o3-optimization-level-for-armlinux)
```
$ cd $HOME/llvm/llvm-3.8.1.src
$ curl https://raw.githubusercontent.com/lemmaa/help/master/patch/0001-ARM-don-t-attempt-to-merge-litpools-referencing-diff.patch | patch -p1
```
Prepare build directory
```
$ mkdir $HOME/llvm/build
$ cd $HOME/llvm/build
```
Do `cmake` configuration
```
$ cmake \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=~/llvm-3.8.1 \
-DLLVM_TARGETS_TO_BUILD="all" \
-DLLVM_BUILD_LLVM_DYLIB=1 \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 \
-DLLVM_BUILD_RUNTIME=0 \
-DLLVM_INCLUDE_TESTS=0 \
-DPYTHON_INCLUDE_DIR=/usr/include/python2.7 \
-DCMAKE_C_FLAGS="-isystem /usr/include -I/usr/include/x86_64-linux-gnu -I$HOME/llvm/llvm-3.8.1.src/tools/cfe-3.8.1.src/include -I$HOME/llvm/build/tools/cfe-3.8.1.src/include" \
-DCMAKE_CXX_FLAGS="-isystem /usr/include -I/usr/include/x86_64-linux-gnu -I$HOME/llvm/llvm-3.8.1.src/tools/cfe-3.8.1.src/include -I$HOME/llvm/build/tools/cfe-3.8.1.src/include" \
$HOME/llvm/llvm-3.8.1.src
```
Build & installation
```
$ make -j8
$ make install
```
Copy a binary missed by installer
```
$ cp bin/clang-tblgen $HOME/llvm-3.8.1/bin
```
Set running environment
```
$ cat <<END >> ~/.profile
# Setting new clang/llvm version
export PATH=$HOME/llvm-3.8.1/bin:$PATH
export LD_LIBRARY_PATH=$HOME/llvm-3.8.1/lib:$LD_LIBRARY_PATH
END
```

#Building lldb-3.8.1 for arm

Prepare arm-linux rootfs
```
# build rootfs for coreclr corss build
$ cd $HOME/git/coreclr
$ sudo ROOTFS_DIR=$HOME/arm-rootfs-llvm/ ./cross/build-rootfs.sh arm

# install prerequisites
$ sudo chroot $HOME/arm-rootfs-llvm/ apt-get -y install lzma-dev liblzma5 \
zlib1g-dev zlib1g openssl libssl-dev libcurl4-openssl-dev \
libkrb5-dev libxml2-dev build-essential swig python2.7-dev libedit-dev libncurses5-dev

# fix missing symbolic links
$ cd $HOME/arm-rootfs-llvm/usr/lib/arm-linux-gnueabihf
$ sudo rm -f libcrypt.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libcrypt.so.1 libcrypt.so
$ sudo rm -f libcom_err.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libcom_err.so.2 libcom_err.so
$ sudo rm -f libexpat.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libexpat.so.1.6.0 libexpat.so
$ sudo rm -f libgcrypt.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libgcrypt.so.11.8.2 libgcrypt.so
$ sudo rm -f libgpg-error.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libgpg-error.so.0 libgpg-error.so
$ sudo rm -f libssl.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libssl.so.1.0.0 libssl.so
$ sudo rm -f libz.so; sudo ln -s ../../../lib/arm-linux-gnueabihf/libz.so.1.2.8 libz.so

```
Prepare build directory
```
$ mkdir $HOME/llvm/build-arm
$ cd $HOME/llvm/build-arm
```
lldb cross compile
```
$ export ROOT_FS=$HOME/arm-rootfs-llvm

$ cmake \
-DCMAKE_INSTALL_PREFIX=$HOME/llvm-3.8.1-arm \
-DCMAKE_CROSSCOMPILING=1 \
-DCMAKE_LIBRARY_ARCHITECTURE=arm-linux-gnueabihf \
-DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc \
-DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ \
-DCMAKE_C_FLAGS=" \
  -isystem $ROOT_FS/usr/include \
  -I$ROOT_FS/usr/include/libxml2 \
  -I$ROOT_FS/usr/include/arm-linux-gnueabihf \
  -I$HOME/llvm/llvm-3.8.1.src/tools/cfe-3.8.1.src/include \
  -I$HOME/llvm/build-arm/tools/cfe-3.8.1.src/include \
" \
-DCMAKE_CXX_FLAGS=" \
  -isystem $ROOT_FS/usr/include \
  -I$ROOT_FS/usr/include/libxml2 \
  -I$ROOT_FS/usr/include/arm-linux-gnueabihf \
  -I$HOME/llvm/llvm-3.8.1.src/tools/cfe-3.8.1.src/include \
  -I$HOME/llvm/build-arm/tools/cfe-3.8.1.src/include \
" \
-DLLVM_TABLEGEN=$HOME/llvm-3.8.1/bin/llvm-tblgen \
-DCLANG_TABLEGEN=$HOME/llvm-3.8.1/bin/clang-tblgen \
-DLLVM_HOST_TRIPLE=arm-linux-gnueabihf \
-DLLVM_TARGET_ARCH='ARM' \
-DLLVM_TARGETS_TO_BUILD='ARM' \
-DLLVM_INCLUDE_TESTS=0 \
-DLLVM_ENABLE_PIC=1 \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 \
-DLLVM_BUILD_RUNTIME=0 \
-DLLVM_INCLUDE_TESTS=0 \
-DLIBXML2_INCLUDE_DIR="$ROOT_FS/usr/include/libxml2" \
-DLIBXML2_LIBRARIES="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libxml2.so" \
-DPYTHON_INCLUDE_DIR="$ROOT_FS/usr/include/python2.7" \
-DPYTHON_LIBRARY="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libpython2.7.so" \
-DPYTHON_EXECUTABLE="$ROOT_FS/usr/bin/python2.7" \
-DCURSES_LIBRARY="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libcurses.so" \
-DCURSES_PANEL_LIBRARY="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libpanel.so" \
-DCMAKE_BUILD_TYPE=release \
$HOME/llvm/llvm-3.8.1.src
```
Build & installation
```
$ make -j8
$ make install
```
Copy a binary missed by installer
```
$ cp bin/clang-tblgen $HOME/llvm-3.8.1-arm/bin
```
Add useful env variables to `.profile`
```
$ cat - <<END >> ~/.profile
#
# Setting env variables for clang/llvm/lldb
#
export LLVM_HOME="\$HOME/llvm-3.8.1"
export PATH="\$LLVM_HOME/bin:\$PATH"
export LD_LIBRARY_PATH="\$LLVM_HOME/lib:\$LD_LIBRARY_PATH"
export PYTHONPATH=\`lldb -P\`
END
```