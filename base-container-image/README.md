# Base Image for OpenRMF APIs using valid DoD Root Certificate Authorities
The DoD uses their own CA root certificates. We need them in the APIs since the APIs call the Keycloak server to validate JWTs. If the Keycloak is using HTTPS using a DoD cert the SSL check will fail without these valid Certs. 

## Create the base image to use in all the APIs

First setup a multi-platform builder if you have not done so like this:

```
docker buildx create --name multiarch-builder --driver docker-container --bootstrap --use
```

Build both platforms to push to a registry like docker.io with `docker buildx build --platform linux/amd64,linux/arm64 -t {{ registry URL}}/openrmf-base:1.15.00 --push .`

For example:

```
docker buildx build --platform linux/amd64,linux/arm64 --no-cache -t docker.io/cingulara/openrmf-base:1.15.00 --push .
```

## How to get the CRT files from the CER files
Use the `openssl` command to get the CRT file you need from the downloaded CER files in the DoD CA ZIP bundle.

```
openssl x509 -inform PEM -in 1-DOD_ID_CA-59.cer -out 1-DOD_ID_CA-59.crt
```

## More Information
Visit https://public.cyber.mil/
