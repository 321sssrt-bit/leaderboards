FROM debian:trixie-slim AS toolchain
ARG VERSION=6.114.514
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && arch="$(uname -m)" \
 && case "$arch" in \
      aarch64|arm64) target=linux-arm64; sha=6b2911fc2775647bb741a17edf2a46ec610992e0a248e464bc78ba4bb03fc27e ;; \
      *) echo "unsupported arch: $arch" >&2; exit 1 ;; \
    esac \
 && tarball="tas-${VERSION}-${target}.tar.gz" \
 && curl -fsSL "https://github.com/321sssrt-bit/tas/releases/download/v${VERSION}/${tarball}" -o "/tmp/${tarball}" \
 && echo "${sha}  /tmp/${tarball}" | sha256sum -c - \
 && mkdir -p /usr/local/lib/tas \
 && tar -xzf "/tmp/${tarball}" --strip-components=1 -C /usr/local/lib/tas \
 && chmod +x /usr/local/lib/tas/tas \
 && ln -s /usr/local/lib/tas/tas /usr/local/bin/tas \
 && rm -f "/tmp/${tarball}" \
 && /usr/local/bin/tas --version

FROM debian:trixie-slim AS tas-dev
COPY --from=toolchain /usr/local/ /usr/local/

FROM debian:trixie-slim AS tas-app
