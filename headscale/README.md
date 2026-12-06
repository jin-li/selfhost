# Headscale

## Docker Deployment

1. Clone the repository.

2. Set up the environment variables by copying the example files.

    There are two sets of configuration files: one with OIDC enabled and one without. Choose the appropriate set based on your authentication requirements. The example below assumes OIDC is enabled.

    - If you choose to use OIDC, copy the OIDC-enabled example configuration files:

        ```bash
        cp .env.example .env
        cp ./headscale/config/config.example.yaml ./headscale/config/config.yaml
        cp ./headplane/config/config.example.yaml ./headplane/config/config.yaml
        ```

    - If you choose not to use OIDC, copy the non-OIDC example configuration files:

        ```bash
        cp .env.example .env
        cp ./headscale/config/config.no-oidc.example.yaml ./headscale/config/config.yaml
        cp ./headplane/config/config.no-oidc.example.yaml ./headplane/config/config.yaml
        ```
    
    If you are using OIDC, make sure to create the necessary OIDC clients in your authentication provider (e.g., Authelia) for both Headscale and Headplane.

3. Make configurations. 
    - Edit the `.env` file to set the data storage path.
    - Edit the `headscale/config/config.yaml` file to configure for Headscale. In the example setup, OIDC is enabled and Authelia is used as the authentication provider. An OIDC client must be created in Authelia for Headscale.
    - Edit the `headplane/config/config.yaml` file to configure for Headplane. In the example setup, OIDC is enabled and Authelia is used as the authentication provider. An OIDC client must be created in Authelia for Headplane.

4. Start the containers:

    ```bash
    docker compose up -d
    ```

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Virtual Private Network VPN (3): Using Headscale to Build Your Own Tailscale Server](https://blog.jinli.io/en/p/virtual-private-network-vpn-3-using-headscale-to-build-your-own-tailscale-server/) ([中文](https://blog.jinli.io/p/虚拟私有网络三使用headscale和tailscale搭建vpn/))
