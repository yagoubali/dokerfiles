# ---------- build stage ----------
FROM ubuntu:22.04 AS build
ARG HIPSTR_VERSION=v0.7
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential git ca-certificates zlib1g-dev libbz2-dev liblzma-dev \
        libcurl4-openssl-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git clone --depth 1 --branch ${HIPSTR_VERSION} \
        https://github.com/HipSTR-Tool/HipSTR.git . \
    && make -j"$(nproc)"

# ---------- runtime stage ----------
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y --no-install-recommends \
        zlib1g libbz2-1.0 liblzma5 libcurl4 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /src/HipSTR /usr/local/bin/HipSTR
COPY --from=build /src/scripts /opt/hipstr/scripts

ENTRYPOINT ["HipSTR"]
CMD ["--help"]
