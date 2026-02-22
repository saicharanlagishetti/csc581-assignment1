FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    git ca-certificates python3 python3-pip python3-venv \
    cmake ninja-build build-essential \
    ccache \
    libx11-dev libxxf86vm-dev libxcursor-dev libxi-dev libxrandr-dev \
    libxinerama-dev libegl-dev libwayland-dev wayland-protocols \
    libgl1-mesa-dev libglu1-mesa-dev \
    libfreetype6-dev libjpeg-dev libpng-dev libtiff-dev \
    libopenal-dev libsndfile1-dev \
    libpulse-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /work
CMD ["bash"]
