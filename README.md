# NGINX SSL Proxy (Proxy Protocol) – Home Assistant app repository

Home Assistant app repository for an NGINX SSL/TLS proxy with an optional separate proxy protocol port and mTLS support.
Forked from [home-assistant/apps-example](https://github.com/home-assistant/apps-example).
The app itself tracks [home-assistant/app-nginx-proxy](https://github.com/home-assistant/app-nginx-proxy); to pull upstream changes:

```sh
git remote add upstream-nginx https://github.com/home-assistant/app-nginx-proxy.git
git fetch upstream-nginx && git merge upstream-nginx/main
```

Apps documentation: <https://developers.home-assistant.io/docs/apps>

[![Open your Home Assistant instance and show the app store with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_store.svg)](https://my.home-assistant.io/redirect/supervisor_store/?repository_url=https%3A%2F%2Fgithub.com%2Ftobsee%2Fapps-nginx-proxy-pp)

## Apps

This repository contains the following apps

### [NGINX SSL Proxy (Proxy Protocol)](./nginx_proxy)

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

_An SSL/TLS proxy with optional separate proxy protocol port and mTLS client certificate verification._

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
