ARG CUDA_VERSION=12.8.1
ARG PYTHON_VERSION=3.10
ARG BUILD_BASE_IMAGE=nvidia/cuda:${CUDA_VERSION}-devel-ubuntu22.04  

FROM ${BUILD_BASE_IMAGE}
WORKDIR /base-build

# COPY . .

ENV GOROOT=/usr/local/go
ENV PATH=$GOROOT/bin:$PATH

RUN apt update \
     && apt install -y unzip wget cmake git sudo python3 pip \
     && pip install pybind11 \
     && rm -rf /tmp/* /var/tmp/* /var/lib/apt/lists/*

# Execute installation in the container
RUN git clone https://github.com/kvcache-ai/Mooncake.git 

RUN cd Mooncake && bash dependencies.sh \
     && apt autoremove -y \
     && apt clean -y \
     && rm -rf /tmp/* /var/tmp/* \
     && find /var/cache/apt/archives /var/lib/apt/lists -not -name lock -type f -delete \
     && find /var/cache -type f -delete

RUN cd Mooncake && rm -rf build || true \
     && mkdir build && cd build \
     && cmake .. -DSTORE_USE_ETCD=ON -DUSE_ETCD=ON -DUSE_HTTP=ON -DUSE_CUDA=ON && make -j$(nproc) && make install

RUN export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/base-build/Mooncake/build/mooncake-common/etcd

# OTHERS
# RUN  pip install torch numpy -i https://pypi.tuna.tsinghua.edu.cn/simple 

# Tencent Cloud
# RUN pip config set global.index-url http://mirrors.cloud.tencent.com/pypi/simple \
#      && pip config set global.trusted-host mirrors.cloud.tencent.com \
#      && pip install torch numpy

