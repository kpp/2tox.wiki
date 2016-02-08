# Dependencies
## Ubuntu
`sudo apt-get install git cmake g++`

`sudo apt-get install libsodium-dev`, if libsodium-dev is accessible for you from apt, otherwise [see howto build libsodium](#compile--install-libsodium-from-source).

## Compile & Install libsodium from source
```
DEPS="$HOME/deps/" # save archive files into that local directory
DEPS_PREFIX_PATH="$DEPS/usr" # local path to install dependencies
mkdir "$DEPS"
mkdir "$DEPS_PREFIX_PATH"

wget https://github.com/jedisct1/libsodium/archive/1.0.0.tar.gz -O $DEPS/libsodium-1.0.0.tar.gz
tar xzvf  $DEPS/libsodium-1.0.0.tar.gz  -C $DEPS
(cd $DEPS/libsodium-1.0.0/; ./autogen.sh; ./configure --prefix=${DEPS_PREFIX_PATH})
make -j4 -C $DEPS/libsodium-1.0.0
make install -C $DEPS/libsodium-1.0.0
```
If you don't need a local installation you may configure without `--prefix=${DEPS_PREFIX_PATH}`.

# Download source code
```
git clone https://github.com/kpp/2tox.git
cd 2tox
git checkout develop # the most fresh but unstable version
```

# Compile
```
~/2tox/ $ mkdir build && cd build
~/2tox/build $ cmake .. -DCMAKE_PREFIX_PATH=${DEPS_PREFIX_PATH} # no need to add -DCMAKE_PREFIX_PATH if libsodium is installed by your package manager
~/2tox/build $ make -j4 # or `cmake --build .` if you don't have make utility installed in your system
~/2tox/build $ make check # or `cmake --build . --target check`
```
# Install
## Ubuntu
```
~/2tox/build $ make package # a .deb file is generated
~/2tox/build $ sudo dpkg -i 2tox-0.0.0-Linux.deb
```
