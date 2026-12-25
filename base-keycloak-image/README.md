# Build your own Keycloak Optimized Container Image

https://www.keycloak.org/server/containers

We of course need to add in our theme and such.

And according to this post https://keycloak.discourse.group/t/keycloak-postgres-in-docker-compose-what-volumes/17068 you have to include your DB type before building for some reason. So all this changed...

```
FROM quay.io/keycloak/keycloak:26.8.4 as builder

# Enable health and metrics support
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true

# OpenRMF Professional configuration items
ENV KC_HTTP_ENABLED=true
ENV KC_HTTP_PORT=8080
ENV KC_HOSTNAME_STRICT=false
ENV PROXY_ADDRESS_FORWARDING=true
ENV KC_HTTP_RELATIVE_PATH=/auth

# Configure a database vendor
ENV KC_DB=postgres

WORKDIR /opt/keycloak
# Add the theme and welcome page setup
COPY ./themes/openrmf/ /opt/keycloak/themes/openrmf/
RUN /opt/keycloak/bin/kc.sh build --spi-x509cert-lookup-provider=nginx

FROM quay.io/keycloak/keycloak:26.8.4
COPY --from=builder /opt/keycloak/ /opt/keycloak/

ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
```

## Build the container

First setup a multi-platform builder if you have not done so like this:

```
docker buildx create --name multiarch-builder --driver docker-container --bootstrap --use
```

Then run this command: 
```
docker buildx build --platform linux/amd64,linux/arm64 --no-cache -t docker.io/cingulara/keycloak-openrmf:26.8.4 --push .
```

## OpenRMF<sup>&reg;</sup> Theme
https://www.keycloak.org/docs/latest/server_development/#_themes has information on building themes. You run it like below and mount the ./openrmf/ theme into /opt/keycloak/themes/openrmf/ like the `Dockerfile` has for building and copying the theme inside the image you build.

```
start --spi-theme-static-max-age=-1 --spi-theme-cache-themes=false --spi-theme-cache-templates=false
```