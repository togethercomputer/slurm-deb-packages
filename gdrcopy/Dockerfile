ARG BASE_IMAGE=cr.eu-north1.nebius.cloud/soperator/cuda:12.9.0-cudnn-devel-ubuntu24.04@sha256:950cced2e52c6b13d7251db8a771188d7ab7d5d7fc9460acdf4b02cd3b14cced

FROM $BASE_IMAGE

ARG DGRCOPY_VERSION=2.5
ARG GDRCOPY_COMMIT=bda1f60346ffd564b12245662758286a6a5d18d6

ARG DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && \
    apt -y install \
        git  \
        build-essential \
        wget \
        devscripts \
        debhelper \
        fakeroot \
        pkg-config \
        dkms

# Download gdrcopy sources
RUN git init gdrcopy && \
    git -C gdrcopy fetch --depth 1 https://github.com/NVIDIA/gdrcopy ${GDRCOPY_COMMIT} && \
    git -C gdrcopy checkout --detach FETCH_HEAD && \
    test "$(git -C gdrcopy rev-parse HEAD)" = "${GDRCOPY_COMMIT}"

# Build deb packages
RUN cd gdrcopy/packages && \
    sed -i 's/gdrdrv-dkms (= @FULL_VERSION@), //g' debian-meta/control && \
    CUDA=/usr/local/cuda ./build-deb-packages.sh && \
    mkdir debs && \
    mv *.deb debs && \
    rm -rf debs/gdrdrv-dkms*.deb && \
    ls -la debs

################################################################
# RESULT
################################################################
# gdrcopy-tests_2.5_amd64.Ubuntu24_04+cuda12.4.deb
# gdrcopy_2.5_amd64.Ubuntu24_04.deb
# libgdrapi_2.5_amd64.Ubuntu24_04.deb
################################################################
