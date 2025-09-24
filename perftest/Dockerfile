ARG CUDA_VERSION=12.8.1  
ARG PYTHON_VERSION=3.12  
  
ARG BUILD_BASE_IMAGE=nvidia/cuda:${CUDA_VERSION}-devel-ubuntu22.04  
ARG FINAL_BASE_IMAGE=nvidia/cuda:${CUDA_VERSION}-runtime-ubuntu22.04  
  
FROM ${BUILD_BASE_IMAGE} AS builder  
  
# Install build dependencies  
RUN apt-get update && \  
    apt-get install -y --no-install-recommends \  
    git build-essential ca-certificates autoconf libtool autotools-dev automake \  
    libibverbs-dev librdmacm-dev libibumad-dev libpci-dev && \  
    apt-get clean && \  
    rm -rf /var/lib/apt/lists/*  
  
# Clone perftest  
# RUN git clone https://github.com/linux-rdma/perftest.git  
COPY . .
  
# Build perftest with CUDA support  
WORKDIR /perftest  
RUN ./autogen.sh && \  
    ./configure CUDA_H_PATH=/usr/local/cuda/include/cuda.h && \  
    make -j && \  
    DESTDIR=/install make install  
  
FROM ${FINAL_BASE_IMAGE}  
  
# Install runtime dependencies  
RUN apt-get update && \  
    apt-get install -y --no-install-recommends \  
    libibverbs1 librdmacm1 libibumad3 ibverbs-providers ibverbs-utils infiniband-diags libpci3 && \  
    apt-get clean && \  
    rm -rf /var/lib/apt/lists/*  
  
COPY --from=builder /install /  
  
ENTRYPOINT ["bash"]  
CMD []