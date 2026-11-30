# ---------- build stage ----------
FROM ubuntu:24.04 AS build
ARG HIPSTR_VERSION=master
ENV DEBIAN_FRONTEND=noninteractive




# Install build tools and HTSlib compression dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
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
RUN git init \
    && git remote add origin https://github.com/HipSTR-Tool/HipSTR.git \
    && git fetch --depth 1 origin ${HIPSTR_COMMIT} \
    && git checkout FETCH_HEAD \
    && make -j"$(nproc)"


# ---------- runtime stage ----------
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends \
        zlib1g libbz2-1.0 liblzma5 libcurl4 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /src/HipSTR /usr/local/bin/HipSTR
COPY --from=build /src/scripts /opt/hipstr/scripts

ENTRYPOINT ["HipSTR"]
CMD ["--help"]
