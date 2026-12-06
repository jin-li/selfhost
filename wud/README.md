# wud

## Introduction

What's Up Docker (wud) is a simple and lightweight web-based dashboard to watch the version of your docker containers. It provides a quick overview of the current version of each container and allows you to easily check for updates.

## Usage

0. Create `.env` file based on the provided template.
1. In `.env`, set the admin username and an Apache APR1 password hash for
   authentication. WUD's `pass` module does not accept bcrypt hashes. Generate
   a compatible value with `htpasswd -nb USER PASSWORD` and use only the hash
   after the first colon. With Compose interpolation, escape literal dollar
   signs as `$$`.
2. Run `docker compose up -d` to deploy the container.
4. The version watch is through adding labels to your docker containers. In the `docker-compose.yml` file of your containers, add the following labels to enable version watch:

    ```yaml
        labels:
        - wud.tag.include=^\d+\.\d+\.\d+$$
        - wud.tag.transform=^(\d+\.\d+)\.\d+$$ => $$1
    ```

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Container (5): Docker Best Practices Guide - Container Update Monitoring Tool WUD (What's Up Docker)](https://blog.jinli.io/en/p/container-5-docker-best-practices-guide-container-update-monitoring-tool-wud-whats-up-docker/) ([中文](https://blog.jinli.io/p/容器5docker最佳实践指南容器更新监测工具wudwhats-up-docker/))
