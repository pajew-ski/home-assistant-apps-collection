# Structurizr local behind nginx for Home Assistant ingress.
#
# Built from the Apache-2.0 source, not FROM structurizr/structurizr: that
# prebuilt image also carries Structurizr's closed server extensions, and
# nothing grants redistributing it, while this image is published on ghcr.io.
# The source build has no closed classes and runs the same `local` command.
#
# Base images are pinned by digest and kept current by Dependabot. The source
# commit is bumped by hand together with `version` in config.yaml.

# The war is architecture independent: build it once, natively.
FROM --platform=$BUILDPLATFORM eclipse-temurin:25-jdk-noble@sha256:4b8048a40721206a8880e8cd3a6a699fb3d94be4afb5c8ff587bbd8b303149a1 AS bau
ARG STRUCTURIZR_COMMIT=b5368825527f2f44ce8e5c148947a0d746dc1f99
RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /src
RUN git init -q . \
    && git fetch -q --depth 1 https://github.com/structurizr/structurizr.git "$STRUCTURIZR_COMMIT" \
    && git checkout -q FETCH_HEAD \
    && ./mvnw -q -B -P 'exclude-playwright,!include-playwright' -pl structurizr-application -am package -DskipTests

FROM eclipse-temurin:25-jre-noble@sha256:e1f573688f5faf6da5726c0edc3a52bfd8b160f512532ba3aa5a37a79d5c9ffb

RUN apt-get update \
    && apt-get install -y --no-install-recommends nginx curl jq \
    && rm -rf /var/lib/apt/lists/*

COPY --from=bau /src/structurizr-application/target/structurizr-1.0.0.war /usr/local/structurizr.war
COPY --from=bau /src/structurizr-themes /usr/local/structurizr-themes
COPY --from=bau /src/LICENSE /usr/local/share/doc/structurizr/LICENSE
COPY rootfs/ /
RUN chmod +x /etc/architecture/run.sh

ENTRYPOINT ["/etc/architecture/run.sh"]
