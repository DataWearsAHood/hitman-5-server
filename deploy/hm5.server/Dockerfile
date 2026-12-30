# syntax=docker/dockerfile:1

# Download and extract the pinned GitHub release asset.
FROM alpine:3 AS fetch

RUN apk add --no-cache ca-certificates curl unzip

ARG LINUX_SERVER_ZIP_URL
ARG LINUX_SERVER_ZIP_SHA256
ARG CONFIG_FILE_URL

RUN test -n "$LINUX_SERVER_ZIP_URL" \
    && test -n "$LINUX_SERVER_ZIP_SHA256" \
    && mkdir -p /tmp/release /out \
    && curl --fail --show-error --location "$LINUX_SERVER_ZIP_URL" \
         --output /tmp/release/server.zip \
    && echo "$LINUX_SERVER_ZIP_SHA256  /tmp/release/server.zip" | sha256sum -c - \
    && unzip -q /tmp/release/server.zip -d /out \
    && chmod +x /out/HM5.Server \
    && rm -rf /tmp/release

# Runtime image; no apt package installation needed.
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS runtime
# https://mcr.microsoft.com/en-us/artifact/mar/dotnet/aspnet/tags
#   6.0[.36] last published 14-Jan-2025
# TODO:
#   - `-bookwork-slim` tag available
#   - pull by sha
# dhi.io images for aspnet only go back to 8.0...

WORKDIR /app

RUN mkdir -p /app/Logs \
    && chown -R 10001:10001 /app

COPY --from=fetch --chown=10001:10001 /out/ ./

USER 10001:10001

EXPOSE 40147
ENTRYPOINT ["./HM5.Server"]
