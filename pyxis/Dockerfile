FROM cr.eu-north1.nebius.cloud/soperator/ubuntu:noble@sha256:8a48136281fe35ee40426bf9933cfff1b2fa9bdfbb82cb7a77a62a2544aa072f

ARG SLURM_VERSION
ARG ENROOT_VERSION
ARG PYXIS_VERSION
ARG ARCH
ARG PYXIS_COMMIT=741344184abd3d181494346ffe5f4dbfe5a0c2ad

ARG DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && \
    apt -y install \
        wget \
        curl \
        git \
        build-essential \
        devscripts \
        debhelper \
        fakeroot \
        autoconf \
        pkg-config \
        libssl-dev \
        libpam0g-dev \
        libtool \
        libjansson-dev \
        libjson-c-dev \
        libmunge-dev \
        libhwloc-dev \
        liblz4-dev \
        flex \
        libevent-dev \
        squashfs-tools \
        zstd

# Add Nebius public registry
COPY pinned/nebius/public.asc /usr/share/keyrings/nebius.asc
RUN codename="$(. /etc/os-release && echo $VERSION_CODENAME)" && \
    echo "deb [signed-by=/usr/share/keyrings/nebius.asc] https://dr.nebius.cloud/ $codename main" > /etc/apt/sources.list.d/nebius.list

# Install enroot (required for pyxis)
ARG ARCH

# Download enroot
COPY pinned/SHA256SUMS /tmp/SHA256SUMS
RUN ARCH_SAFE=$([ "$ARCH" = "linux/amd64" ] && echo "amd64" || echo "arm64") && \
    curl -fSsL -o /tmp/enroot_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb https://github.com/NVIDIA/enroot/releases/download/v${ENROOT_VERSION}/enroot_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb && \
    curl -fSsL -o /tmp/enroot+caps_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb https://github.com/NVIDIA/enroot/releases/download/v${ENROOT_VERSION}/enroot+caps_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb && \
    cd /tmp && \
    grep -F "  enroot_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb" /tmp/SHA256SUMS | sha256sum -c - && \
    grep -F "  enroot+caps_${ENROOT_VERSION}-1_${ARCH_SAFE}.deb" /tmp/SHA256SUMS | sha256sum -c -

# Install downloaded packages & rm them
RUN apt-get update && \
    apt install -y /tmp/*.deb && \
    rm -rf /tmp/*.deb /tmp/SHA256SUMS && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -m 777 /usr/share/enroot/enroot-data && \
    mkdir -m 755 /run/enroot && \
    setcap cap_sys_admin+pe /usr/bin/enroot-mksquashovlfs && \
    setcap cap_sys_admin,cap_mknod+pe /usr/bin/enroot-aufs2ovlfs

COPY slurm-debs/slurm-smd_*.deb slurm-debs/slurm-smd-dev_*.deb /tmp/slurm/
RUN <<EOR
    apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get -y install --fix-broken \
        /tmp/slurm/*.deb && \
    rm -rf /tmp/slurm/*.deb && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
EOR
        
# Download and build pyxis deb
# TODO @itechdima: keep watching this PR https://github.com/NVIDIA/pyxis/pull/155
RUN cd /usr/src && \
    git init pyxis-"$PYXIS_VERSION" && \
    git -C pyxis-"$PYXIS_VERSION" fetch --depth 1 https://github.com/itechdima/pyxis "$PYXIS_COMMIT" && \
    git -C pyxis-"$PYXIS_VERSION" checkout --detach FETCH_HEAD && \
    test "$(git -C pyxis-"$PYXIS_VERSION" rev-parse HEAD)" = "$PYXIS_COMMIT" && \
    rm -rf pyxis-"$PYXIS_VERSION"/.git && \
    cd pyxis-"$PYXIS_VERSION" && \
    ARCH=$(uname -m) && \
    sed -i "s/^VERSION\s\+?=\s\+.*/VERSION   ?= ${SLURM_VERSION}-${PYXIS_VERSION}/" Makefile && \
    sed -i "s|dh_auto_install -- prefix=.*|dh_auto_install -- prefix=/usr libdir=/usr/lib/${ARCH}-linux-gnu datarootdir=/usr/share|" debian/rules && \
    { echo "nvslurm-plugin-pyxis (${SLURM_VERSION}-${PYXIS_VERSION}-1) UNRELEASED; urgency=medium"; echo ""; echo "  * Release ${PYXIS_VERSION} for Slurm ${SLURM_VERSION}"; echo ""; echo " -- NEBIUS <amialiusik@nebius.com>  Tue, 28 Jan 2025 00:17:05 +0000"; echo ""; cat debian/changelog; } > debian/changelog.new && mv debian/changelog.new debian/changelog && \
    make orig && \
    make deb

################################################################
# RESULT
################################################################
#ls -la ../nvslurm-plugin-pyxis_24.11.5-0.21.0-1_amd64.deb
#-rw-r--r-- 1 root root 21698 Jun 19 12:32 ../nvslurm-plugin-pyxis_24.11.5-0.21.0-1_amd64.deb
################################################################

# Move deb files
RUN mkdir /usr/src/debs && \
    mv /usr/src/nvslurm-plugin-pyxis*.deb /usr/src/debs/
