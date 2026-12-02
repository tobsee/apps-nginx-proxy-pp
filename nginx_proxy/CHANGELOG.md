# Changelog

## 0.1.4

- Add `use_ssl_backend` option (from upstream) for Home Assistant instances serving HTTPS themselves
- Add optional HTTP/3 (QUIC) support on port 443 (from upstream); the proxy protocol port 8444 stays TCP-only
- Forward `$host` when the Host header is empty (needed for HTTP/3 with Home Assistant 2026.7+)
- Use `bashio::app.port` instead of the deprecated `bashio::addon.port`
- Update setup docs for the Home Assistant 2026.8 reverse proxy settings

## 0.1.3

- Drop DHE ciphers to match the current Mozilla intermediate TLS profile
- Add `client_max_body_size_megabytes` option (from upstream) to allow larger uploads through the proxy
- Move s6 user bundle to `user-bundles.d` (matches upstream, removes deprecation warning)

## 0.1.2

- Enable post-quantum TLS key exchange (X25519MLKEM768), with classic curves kept as fallback

## 0.1.1

- Update to Alpine 3.24 base image
- Require nginx >= 1.30.7 to fix the known nginx security vulnerabilities
- Run `apk upgrade` during the image build so security updates are always included
- Pin `tj-actions/changed-files` to a commit SHA in CI

## 0.1.0

- Renamed from "add-on" to "app" and moved repository to `tobsee/apps-nginx-proxy-pp`
- Updated to Alpine 3.23 base image (build config moved from `build.yaml` into the Dockerfile)
- Dropped deprecated `armhf`, `armv7` and `i386` architectures

## 0.0.3

- Add mutual TLS (mTLS) support for client certificate verification
- Add `mtls` and `client_certfile` configuration options
- Add startup validation for mTLS configuration

## 0.0.2

- Add port validation and fix documentation for split proxy protocol

## 0.01

- Add possibility to split https and tcp traffic
