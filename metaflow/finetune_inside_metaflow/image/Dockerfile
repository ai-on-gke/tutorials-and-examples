# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

FROM nvidia/cuda:13.5.1-runtime-ubuntu24.04

RUN apt-get update && \
    apt-get -y --no-install-recommends install python3-dev gcc python3-pip python3-venv git && \
    rm -rf /var/lib/apt/lists/*

ADD requirements.txt /tmp/requirements.txt

RUN python3 -m venv /opt/venv

ENV PATH="/opt/venv/bin:${PATH}"

RUN pip install --no-cache-dir -r /tmp/requirements.txt

RUN rm /tmp/requirements.txt

ENV PYTHONUNBUFFERED=1
