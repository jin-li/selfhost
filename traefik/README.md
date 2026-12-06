# traefik

## Introduction

Traefik is a modern reverse proxy and load balancer that makes deploying microservices easy. It automatically discovers services and routes traffic to them based on configuration.

## Usage

0. Create `.env` file based on the provided templates.
1. In `.env`, set the Cloudflare API token and email for authentication. Set acme email for TLS.
2. Create `dynamic` folder based on `dynamic.example` for hosting the file-based dynamic configurations. Add your desired routes and services in the `dynamic` folder. You can refer to the example configuration files in `dynamic.example` for guidance.
3. Run `docker compose up -d` to deploy the container.

## Note

- After adding a new dynamic configuration file, you don't need to restart the Traefik container. Traefik automatically detects changes in the `dynamic` folder and reloads the configuration.

## Related blog posts

These posts describe how this service is deployed and used. Their
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Accessing Personal Websites from the Public Network (2) - Traefik Reverse Proxy Configuration](https://blog.jinli.io/en/p/accessing-personal-websites-from-the-public-network-2-traefik-reverse-proxy-configuration/) ([中文](https://blog.jinli.io/p/从公网访问个人网站二traefik反向代理配置/))
- [Automatic TLS Certificates with Traefik and Let's Encrypt](https://blog.jinli.io/en/p/automatic-tls-certificates-with-traefik-and-lets-encrypt/) ([中文](https://blog.jinli.io/p/使用traefik和lets-encrypt实现自动tls证书/))
