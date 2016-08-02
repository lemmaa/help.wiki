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