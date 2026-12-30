# syntax=docker/dockerfile:1

# Download and extract the pinned GitHub release asset.
FROM alpine:3 AS fetch

RUN apk add --no-cache ca-certificates curl unzip

ARG LINUX_SERVER_ZIP_URL
ARG LINUX_SERVER_ZIP_SHA256
ARG CONFIG_FILE_URL

RUN test -n "$LINUX_SERVER_ZIP_URL" \
    && test -n "$LINUX_SERVER_ZIP_SHA256" \
    && mkdir -p /tmp/release /out/Logs \
    && curl --fail --show-error --location "$LINUX_SERVER_ZIP_URL" \
         --output /tmp/release/server.zip \
    && echo "$LINUX_SERVER_ZIP_SHA256  /tmp/release/server.zip" | sha256sum -c - \
    && unzip -q /tmp/release/server.zip -d /out \
    && chmod +x /out/HM5.Server \
    && rm -rf /tmp/release

FROM mcr.microsoft.com/dotnet/aspnet@sha256:e2d7d11ee4c8f580dd659f1c6cf7bc0141d63241040bdb293024eb676c3238bd AS runtime
# Pin version by SHA256, so upstream tag changes/injections won't be consumed
# https://mcr.microsoft.com/en-us/artifact/mar/dotnet/aspnet/tag/11.0.1-azurelinux4.0-distroless
#   original 6.0[.36] last published 14-Jan-2025...

# dhi.io images for aspnet only go back to .NET 8.0...

WORKDIR /app

COPY --from=fetch --chown=10001:10001 /out/ ./

USER 10001:10001

EXPOSE 40147
ENTRYPOINT ["./HM5.Server"]
