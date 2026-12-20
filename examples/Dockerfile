# Sidecar / standalone proxy container powered by svrvpn-manager.
# curlimages/curl already has sh, curl, tar, gzip and CA certificates,
# so no apt/apk repository is needed (useful when distro repos are blocked).
FROM curlimages/curl:8.10.1

USER root
COPY svrvpn-manager /usr/local/bin/svrvpn-manager
RUN chmod 755 /usr/local/bin/svrvpn-manager
USER curl_user

# Pre-install the client at build time (sing-box also serves Outline keys).
# Other options: hiddify | xray | mihomo
RUN svrvpn-manager install singbox

ENV SVRVPN_CLIENT=outline \
    SVRVPN_LISTEN=0.0.0.0 \
    SVRVPN_PORT=1080
# Provide the key at runtime:  -e SVRVPN_SUBSCRIPTION='ss://...'
ENTRYPOINT ["svrvpn-manager", "run"]
