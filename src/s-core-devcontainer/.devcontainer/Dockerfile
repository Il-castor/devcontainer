# *******************************************************************************
# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#
# This program and the accompanying materials are made available under the
# terms of the Apache License Version 2.0 which is available at
# https://www.apache.org/licenses/LICENSE-2.0
#
# SPDX-FileCopyrightText: 2026 Contributors to the Eclipse Foundation
# SPDX-License-Identifier: Apache-2.0
# *******************************************************************************

FROM dustynv/torch2trt:r36.4.0-cu128-24.04

LABEL dev.containers.features="common"

COPY tools /usr/local/share/score-tools

RUN userdel -f -r ubuntu

# Do not use the Python virtualenv provided by the NVIDIA base image
ENV VIRTUAL_ENV=""
ENV PATH="/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin"

# Use normal PyPI for generic Python packages/features
ENV PIP_INDEX_URL="https://pypi.org/simple"
ENV PIP_EXTRA_INDEX_URL=""

# Required by pipx on Ubuntu 24.04
RUN apt-get update \
    && apt-get install -y python3-pip python3-venv python3-full \
    && rm -rf /var/lib/apt/lists/*
