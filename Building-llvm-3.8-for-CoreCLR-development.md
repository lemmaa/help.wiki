#Building llvm-3.8 for x64

Prepare source directory
```
$ mkdir $HOME/llvm
$ cd $HOME/llvm
$ tar xJf llvm-3.8.0.src.tar.xz
$ cd llvm-3.8.0.src/tools
$ tar xJf cfe-3.8.0.src.tar.xz
$ tar xJf lldb-3.8.0.src.tar.xz
```
Apply TLS patch for ARM
(https://github.com/dotnet/coreclr/blob/master/Documentation/building/linux-instructions.md#how-to-enable--o3-optimization-level-for-armlinux)
```
$ cd $HOME/llvm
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
-DLLVM_TARGETS_TO_BUILD="all" \
-DCMAKE_INSTALL_PREFIX=~/llvm-3.8 \
-DLLVM_BUILD_LLVM_DYLIB=1 \
-DLLDB_DISABLE_LIBEDIT=1 \
-DLLDB_DISABLE_CURSES=1 \
-DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 \
-DLLVM_BUILD_RUNTIME=0 \
-DLLVM_INCLUDE_TESTS=0 \
-DPYTHON_INCLUDE_DIR=/usr/include/python2.7 \
$HOME/llvm/llvm-3.8.0.src
```
Build & installation
```
$ make -j8
$ make install
```
Set running environment
```
$ cat <<END >> ~/.profile
# Setting new clang/llvm version
export PATH=$HOME/llvm-3.8/bin:$PATH
export LD_LIBRARY_PATH=$HOME/llvm-3.8/lib:$LD_LIBRARY_PATH
END
```

#Building lldb-3.8 for arm

Prepare build directory
```
$ mkdir $HOME/llvm/build-arm
$ cd $HOME/llvm/build-arm
```
lldb cross compile
```
$ export ROOT_FS=$HOME/arm-rootfs-llvm

$ cmake \
-DCMAKE_INSTALL_PREFIX=$HOME/llvm-3.8-arm \
-DCMAKE_CROSSCOMPILING=1 \
-DCMAKE_LIBRARY_ARCHITECTURE=arm-linux-gnueabihf \
-DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc \
-DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ \
-DLLVM_TABLEGEN=$HOME/llvm-3.8/bin/llvm-tblgen \
-DCLANG_TABLEGEN=$HOME/llvm-3.8/bin/clang-tblgen \
-DLLVM_HOST_TRIPLE=arm-linux-gnueabihf \
-DLLVM_TARGET_ARCH='ARM' \
-DLLVM_TARGETS_TO_BUILD='ARM' \
-DLLVM_INCLUDE_TESTS=0 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_ENABLE_PIC=1 \
-DLLDB_DISABLE_LIBEDIT=1 \
-DLLDB_DISABLE_CURSES=1 \
-DLLDB_DISABLE_PYTHON=1 \
-DCMAKE_C_FLAGS="-isystem $ROOT_FS/usr/include -I$ROOT_FS/usr/include/arm-linux-gnueabihf -I$HOME/llvm/llvm-3.8.0.src/tools/cfe-3.8.0.src/include -I$HOME/llvm/build-arm/tools/cfe-3.8.0.src/include" \
-DCMAKE_CXX_FLAGS="-isystem $ROOT_FS/usr/include -I$ROOT_FS/usr/include/arm-linux-gnueabihf -I$HOME/llvm/llvm-3.8.0.src/tools/cfe-3.8.0.src/include -I$HOME/llvm/build-arm/tools/cfe-3.8.0.src/include" \
-DLIBXML2_LIBRARIES="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libxml2.so.2" \
-DLIBXML2_INCLUDE_DIR="$ROOT_FS/usr/include/libxml2" \
-DPYTHON_INCLUDE_DIR="$ROOT_FS/usr/include/python2.7" \
-DPYTHON_LIBRARIES="$ROOT_FS/usr/lib/arm-linux-gnueabihf/libpython2.7.so" \
-DCMAKE_BUILD_TYPE=release \
$HOME/llvm/llvm-3.8.0.src
```