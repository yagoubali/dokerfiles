# ---------- build stage ----------
FROM ubuntu:24.04 AS build
ARG HIPSTR_VERSION=master
ENV DEBIAN_FRONTEND=noninteractive




# Install build tools and HTSlib compression dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    g++-11 \
    gcc-11 \
    git \
    libbz2-dev \
    libcurl4-openssl-dev \
    liblzma-dev \
    libssl-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src

ARG HIPSTR_COMMIT=master

WORKDIR /src
RUN git clone https://github.com/HipSTR-Tool/HipSTR  && cd HipSTR && make CC=gcc-11 CXX=g++-11 -j"$(nproc)"



# ---------- runtime stage ----------
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends \
        zlib1g libbz2-1.0 liblzma5 libcurl4 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /src/HipSTR /usr/local/bin/HipSTR
#COPY --from=build /src/scripts /opt/hipstr/scripts

ENV PATH="/usr/local/bin/HipSTR:${PATH}"

ENTRYPOINT ["HipSTR"]
CMD ["--help"]
