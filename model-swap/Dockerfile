# llama-swap in front of model servers that stay running and load their model on
# request. The release binary is static, so a small base with curl and socat is enough.
FROM alpine:3.23@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2
RUN apk add --no-cache curl socat
ADD --checksum=sha256:b92b461f4b2603f894e916acddfb6199b47a742407bcfde4354c130b0c237d1a \
    https://github.com/mostlygeek/llama-swap/releases/download/v286/llama-swap_286_linux_amd64.tar.gz \
    /tmp/llama-swap.tar.gz
RUN tar -xzf /tmp/llama-swap.tar.gz -C /usr/local/bin llama-swap && rm /tmp/llama-swap.tar.gz
COPY --chmod=755 gpu-model /usr/local/bin/gpu-model
USER 65534:65534
EXPOSE 8080
ENTRYPOINT ["llama-swap"]
CMD ["-config", "/etc/llama-swap/config.yaml", "-listen", ":8080"]
