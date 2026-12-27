FROM golang:1.27 AS buildtools

RUN go install github.com/bazelbuild/buildtools/buildozer@latest \
    github.com/bazelbuild/buildtools/buildifier@latest

FROM eclipse-temurin:25-jre-noble

ARG COPYBARA_VERSION=v20261221
ARG COPYBARA_SHA256=d3ae64cdd38c9e058d8f3795613ac2ba0de2efc59a8f03745a83bd028c71bc8c

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install --no-install-recommends -y \
        ca-certificates \
        curl \
        git \
        mercurial \
        openssh-client \
        quilt && \
    rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/copybara_deploy.jar "https://github.com/google/copybara/releases/download/${COPYBARA_VERSION}/copybara_deploy.jar" && \
    echo "${COPYBARA_SHA256}  /tmp/copybara_deploy.jar" | sha256sum -c - && \
    install -d /opt/copybara && \
    install -m 0644 /tmp/copybara_deploy.jar /opt/copybara/copybara_deploy.jar && \
    rm -f /tmp/copybara_deploy.jar

COPY --from=buildtools /go/bin/buildozer /go/bin/buildifier /usr/local/bin/
COPY copybara /usr/local/bin/copybara

RUN chmod +x /usr/local/bin/copybara

ENTRYPOINT ["/usr/local/bin/copybara"]
CMD ["migrate", "copy.bara.sky"]
WORKDIR /usr/src/app
