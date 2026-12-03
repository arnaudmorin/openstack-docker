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
RUN python3 -m venv designate && \
    /opt/openstack/designate/bin/pip install --upgrade pip setuptools

# Hash of the upstream sources (see upstream-ref.sh), so the build cache
# is invalidated as soon as upstream moves
ARG UPSTREAM_REF

# Install designate
WORKDIR /src/designate
RUN git clone https://opendev.org/openstack/designate.git . -b stable/2026.2 && \
    /opt/openstack/designate/bin/pip install -r requirements.txt -c https://opendev.org/openstack/requirements/raw/branch/stable/2026.2/upper-constraints.txt .

# Install some extras stuff
RUN /opt/openstack/designate/bin/pip install PyMySQL python-memcached redis -c https://opendev.org/openstack/requirements/raw/branch/stable/2026.2/upper-constraints.txt

# Install uwsgi, with internal routing support from libpcre2-dev
RUN /opt/openstack/designate/bin/pip install uwsgi

# Custom oslo.messaging
RUN /opt/openstack/designate/bin/pip install git+https://github.com/arnaudmorin/oslo.messaging.git@stable/2026.2
# NOTE(arnaud) BlazingMQ SDK with authentication and TLS, from the fork until it is released upstream
RUN /opt/openstack/designate/bin/pip install https://github.com/arnaudmorin/blazingmq-sdk-python/releases/download/v1.2.3-secure.cdec8fc/blazingmq-1.2.3-cp313-cp313-manylinux_2_28_x86_64.whl

#
# Runner
#
FROM debian:trixie-slim
LABEL maintainer="Arnaud Morin <arnaud.morin@gmail.com>"

RUN apt-get update && apt-get install -y \
    python3 dumb-init libpython3.13 libpcre2-8-0 sudo bind9 bind9-dnsutils \
    vim curl procps \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/openstack/designate /opt/openstack/designate
COPY --from=builder /src/designate/etc/designate /etc/designate

RUN ln -s /opt/openstack/designate/bin/designate-rootwrap /usr/bin/designate-rootwrap
RUN ln -s /opt/openstack/designate/bin/privsep-helper /usr/bin/privsep-helper
