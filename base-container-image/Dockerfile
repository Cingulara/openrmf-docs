# build runtime image
FROM docker.io/alpine:3.25.1
RUN apk update && apk upgrade --no-cache && apk add --no-cache ca-certificates openssh libstdc++ libintl icu
# copy all the DoD CA certs and PEM files to import
COPY ./ca-root/ /usr/local/share/ca-certificates/
RUN update-ca-certificates