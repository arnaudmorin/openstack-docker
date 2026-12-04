#
# Builder
#
FROM debian:trixie-slim AS builder
LABEL maintainer="Arnaud Morin <arnaud.morin@gmail.com>"

RUN apt-get update && apt-get install -y \
    python3 python3-venv python3-pip python3-dev git libpcre2-dev \
    && rm -rf /var/lib/apt/lists/*

RUN git config --global user.email "arnaud.morin@gmail.com" && git config --global user.name "Arnaud M."

# Create venv
WORKDIR /opt/openstack/
RUN python3 -m venv manila && \
    /opt/openstack/manila/bin/pip install --upgrade pip setuptools

# Hash of the upstream sources (see upstream-ref.sh), so the build cache
# is invalidated as soon as upstream moves
ARG UPSTREAM_REF

# Install manila
WORKDIR /src/manila
RUN git clone https://opendev.org/openstack/manila.git . -b stable/2026.2 && \
    /opt/openstack/manila/bin/pip install -r requirements.txt -c https://opendev.org/openstack/requirements/raw/branch/stable/2026.2/upper-constraints.txt .

# Install some extras stuff
RUN /opt/openstack/manila/bin/pip install PyMySQL python-memcached redis -c https://opendev.org/openstack/requirements/raw/branch/stable/2026.2/upper-constraints.txt

# Install uwsgi, with internal routing support from libpcre2-dev
RUN /opt/openstack/manila/bin/pip install uwsgi

# Custom oslo.messaging
RUN /opt/openstack/manila/bin/pip install git+https://github.com/arnaudmorin/oslo.messaging.git@stable/2026.2
# NOTE(arnaud) BlazingMQ SDK with authentication and TLS, from the fork until it is released upstream
RUN /opt/openstack/manila/bin/pip install https://github.com/arnaudmorin/blazingmq-sdk-python/releases/download/v1.2.3-secure.cdec8fc/blazingmq-1.2.3-cp313-cp313-manylinux_2_28_x86_64.whl

#
# Runner
#
FROM debian:trixie-slim
LABEL maintainer="Arnaud Morin <arnaud.morin@gmail.com>"

# NOTE(arnaud) lvm2, e2fsprogs and nfs-kernel-server (exportfs) for the LVM share driver
RUN apt-get update && apt-get install -y \
    python3 dumb-init libpython3.13 libpcre2-8-0 sudo lvm2 e2fsprogs nfs-kernel-server \
    vim curl procps \
    && rm -rf /var/lib/apt/lists/*

# NOTE(arnaud) no udev in the container: let LVM create the device nodes itself
RUN sed -i -E 's/^(\s*)# (udev_sync|udev_rules) = 1/\1\2 = 0/' /etc/lvm/lvm.conf && \
    grep -E '^\s*(udev_sync|udev_rules) = 0' /etc/lvm/lvm.conf

# NOTE(arnaud) the NFS server runs on the host, the NFS helper only checks it is active
RUN printf '#!/bin/sh\necho active\n' > /usr/bin/systemctl && chmod +x /usr/bin/systemctl

# NOTE(arnaud) lvextend -r looks for the share mount point in /etc/mtab
RUN ln -s /proc/self/mounts /etc/mtab

COPY --from=builder /opt/openstack/manila /opt/openstack/manila
COPY --from=builder /src/manila/etc/manila /etc/manila

RUN ln -s /opt/openstack/manila/bin/manila-rootwrap /usr/bin/manila-rootwrap
RUN ln -s /opt/openstack/manila/bin/privsep-helper /usr/bin/privsep-helper
