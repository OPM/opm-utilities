FROM nvidia/cuda:12.6.2-devel-ubuntu24.04
ARG opm_version=master
ARG build_threads=4
ARG build_type=Release

RUN apt-get update &&\
    DEBIAN_FRONTEND=noninteractive apt-get install -y software-properties-common &&\
    apt-add-repository -y ppa:opm/ppa && apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
    build-essential\
    cmake\
    curl\
    libdune-common-dev\
    libdune-grid-dev\
    libdune-istl-dev\
    gfortran\
    git\
    libboost-all-dev\
    libmetis-dev\
    libomp-dev\
    libopenblas-dev\
    libopenmpi-dev\
    libsuitesparse-dev\
    libtrilinos-zoltan-dev\
    m4\
    python3-dev\
    rocm-cmake\
    unzip\
    valgrind\
    wget\
    doxygen &&\
    apt-get clean && rm -rf /var/lib/apt/lists/*

RUN fmt_version=12.2.1 && \
    wget -O /tmp/fmt.zip "https://github.com/fmtlib/fmt/releases/download/${fmt_version}/fmt-${fmt_version}.zip" && \
    echo "870a49acec5bcdab236aeea834ebd7f0b8548a7d8cea33c996b6873a37f2d50c  /tmp/fmt.zip" | sha256sum -c - && \
    unzip -q /tmp/fmt.zip -d /tmp && \
    cmake -S "/tmp/fmt-${fmt_version}" -B /tmp/fmt-build \
        -DCMAKE_BUILD_TYPE="${build_type}" -DFMT_DOC=OFF -DFMT_TEST=OFF && \
    cmake --build /tmp/fmt-build --parallel "${build_threads}" && \
    cmake --install /tmp/fmt-build && \
    rm -rf /tmp/fmt.zip "/tmp/fmt-${fmt_version}" /tmp/fmt-build

RUN mkdir /sources; cd /sources && \
    git clone https://github.com/opm/opm-common &&\
    git clone https://github.com/opm/opm-grid &&\
    git clone https://github.com/opm/opm-simulators &&\
    git clone https://github.com/opm/opm-upscaling &&\
    git clone https://github.com/opm/opm-utilities && \
    if [ ${opm_version} != "master" ]; then \
        cd opm-common && git checkout release/${opm_version}/final && cd .. &&\
        cd opm-grid && git checkout release/${opm_version}/final && cd .. &&\
        cd opm-simulators && git checkout release/${opm_version}/final && cd .. &&\
        cd opm-upscaling && git checkout release/${opm_version}/final && cd ..;\
    fi &&\
    cp opm-utilities/opm-super/CMakeLists.txt ./ && \
    mkdir build && cd build &&\
    cmake \
        -DUSE_OPENCL=OFF \
        -DUSE_GPU_BRIDGE=OFF \
        -DCMAKE_BUILD_TYPE=${build_type} \
        -DWITH_NATIVE=OFF \
        -DWITH_NDEBUG=ON \
        -DCMAKE_CUDA_ARCHITECTURES="90;80;86;61;60;70;75" \
        ..\
    && make -j${build_threads} flow &&\
    mv opm-simulators/bin/flow /usr/local/bin/flow && \
    cd /  && \
    rm -rf /sources

ENTRYPOINT ["/usr/local/bin/flow"]
CMD ["--help"]
RUN useradd opm
USER opm

