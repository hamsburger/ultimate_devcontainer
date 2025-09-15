ARG JAVA_VERSION=17
FROM mcr.microsoft.com/devcontainers/base:jammy
ENV PYTHONUNBUFFERED 1

# [Optional] If your requirements rarely change, uncomment this section to add them to the image.
# COPY requirements.txt /tmp/pip-tmp/
# RUN pip3 --disable-pip-version-check --no-cache-dir install -r /tmp/pip-tmp/requirements.txt \
#    && rm -rf /tmp/pip-tmp

# [Optional] Uncomment this section to install additional OS packages.
# RUN apt-get aupdate && export DEBIAN_FRONTEND=noninteractive \
#     && apt-get -y install --no-install-recommends <your-package-list-here>

# Install the Postgres client (psql)
RUN apt-get update \
 && apt-get install -y --no-install-recommends postgresql-client python3-pip wget openjdk-17-jdk \
 && rm -rf /var/lib/apt/lists/*

# Bind mount so we don't have to copy requirements.txt in
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
pip install --requirement /tmp/requirements.txt

ENV HOME=/home/vscode/

# Install scala and sbt
RUN bash -c "curl -s https://get.sdkman.io | bash \
    && chmod +x $HOME/.sdkman/bin/sdkman-init.sh \
    && source $HOME/.sdkman/bin/sdkman-init.sh \
    && sdk install scala 2.12.17 \
    && sdk install sbt 1.11.0 \
    && chmod +x $HOME/.sdkman/candidates/scala/2.12.17/bin/scala \
    && chmod +x $HOME/.sdkman/candidates/sbt/1.11.0/bin/sbt"

# RUN mkdir -p $CONDA_DIR \
# && wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /tmp/miniconda.sh \
# && bash /tmp/miniconda.sh -b -u -p "$CONDA_DIR" \
# && rm -rf /tmp/miniconda.sh

# ENV PATH="$CONDA_DIR/bin:${PATH}"
## https://stackoverflow.com/questions/43655291/dynamically-set-java-home-of-docker-container
RUN export JAVA_HOME="$(dirname $(dirname $(readlink -f $(which java))))"

# # Install Spark
RUN cd /tmp && \
    wget https://archive.apache.org/dist/spark/spark-3.5.0/spark-3.5.0-bin-hadoop3-scala2.13.tgz && \
    cd / && \
    tar -xzf /tmp/spark-3.5.0-bin-hadoop3-scala2.13.tgz && \
    mv /spark-3.5.0-bin-hadoop3-scala2.13 /spark && \
    rm -rf /tmp/spark-3.5.0-bin-hadoop3-scala2.13.tgz

ENV SPARK_HOME=/spark
