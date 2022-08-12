# Install


```
git clone -b [release_tag] https://github.com/protocolbuffers/protobuf.git
git submodule update --init --recursive
cmake .
cmake --build . --parallel 10
ctest --verbose
sudo cmake --install .
```