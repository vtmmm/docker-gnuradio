FROM ubuntu:22.04

LABEL org.opencontainers.image.authors="Federico 'Larroca' La Rocca <flarroca@fing.edu.uy>" \
      org.opencontainers.image.source="https://github.com/git-artes/docker-gnuradio" \
      org.opencontainers.image.description="GNU Radio 3.9 development environment on Ubuntu 22.04 LTS"

ARG USER_NAME=gnuradio
ARG USER_UID=1000
ARG USER_GID=1000

RUN set -eux; \
    export DEBIAN_FRONTEND=noninteractive; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        gnupg \
        software-properties-common; \
    add-apt-repository -y ppa:gnuradio/gnuradio-releases-3.9; \
    apt-get update; \
    apt-get install -y \
        build-essential \
        clang-format \
        cmake \
        gir1.2-gtk-3.0 \
        git \
        gnuradio \
        gnuradio-dev \
        libboost-all-dev \
        libcppunit-dev \
        libgsl-dev \
        liblog4cpp5-dev \
        liborc-dev \
        pkg-config \
        pybind11-dev \
        python3-dev \
        python3-packaging \
        python3-pip \
        python3-pygccxml \
        python3-pytest \
        sudo \
        vim; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    if id -nu "${USER_UID}" >/dev/null 2>&1; then \
        EXISTING_USER="$(id -nu "${USER_UID}")"; \
        userdel -r "${EXISTING_USER}" 2>/dev/null || userdel "${EXISTING_USER}"; \
    fi; \
    if getent group "${USER_GID}" >/dev/null 2>&1; then \
        EXISTING_GROUP="$(getent group "${USER_GID}" | cut -d: -f1)"; \
        groupmod -n "${USER_NAME}" "${EXISTING_GROUP}"; \
    else \
        groupadd --gid "${USER_GID}" "${USER_NAME}"; \
    fi; \
    useradd --create-home --shell /bin/bash \
        --uid "${USER_UID}" --gid "${USER_GID}" \
        --groups sudo,audio "${USER_NAME}"; \
    if getent group plugdev >/dev/null 2>&1; then \
        usermod -aG plugdev "${USER_NAME}"; \
    fi; \
    echo "${USER_NAME} ALL=(ALL) NOPASSWD:ALL" > "/etc/sudoers.d/${USER_NAME}"; \
    chmod 0440 "/etc/sudoers.d/${USER_NAME}"; \
    install -d -o "${USER_UID}" -g "${USER_GID}" \
        "/home/${USER_NAME}/persistent" \
        "/home/${USER_NAME}/persistent/local"

USER ${USER_NAME}
WORKDIR /home/${USER_NAME}

ENV OOT_PREFIX="/home/${USER_NAME}/persistent/local"
ENV CMAKE_PREFIX_PATH="${OOT_PREFIX}" \
    PYTHONPATH="${OOT_PREFIX}/lib/python3/dist-packages:/usr/local/lib/python3/dist-packages" \
    LD_LIBRARY_PATH="${OOT_PREFIX}/lib:/usr/local/lib" \
    PKG_CONFIG_PATH="${OOT_PREFIX}/lib/pkgconfig:/usr/local/lib/pkgconfig" \
    GRC_BLOCKS_PATH="${OOT_PREFIX}/share/gnuradio/grc/blocks:/usr/local/share/gnuradio/grc/blocks" \
    PATH="${OOT_PREFIX}/bin:${PATH}"

CMD ["/bin/bash"]
