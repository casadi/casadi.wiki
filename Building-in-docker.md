
```sudo docker run --rm -v `pwd`:/local -it ubuntu:focal /bin/bash```

`apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y cmake swig g++ python3-dev python3-numpy`

`cmake -DWITH_PYTHON=ON -DPYTHON_PREFIX=/local/pythonme ..`
`export PYTHONPATH=/local/pythonme`
`python3`