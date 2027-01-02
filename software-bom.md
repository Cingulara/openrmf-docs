# OpenRMF Software Bill of Materials

For OpenRMF<sup>&reg;</sup> we have a few components used to create the software. They are listed below just so you have it in case you need to get this approved or are going for an Authorization to Operate. The application runs in containers so mainly it is the container runtime you need. But the other technologies are included here as well. 

* Docker, Podman with podman-compose, Docker Desktop or Kubernetes with OCI-compliant runtime
* Keycloak 26.8.4 or higher
* .NET Core 8 runtime (for building if you want)
* NATS messaging server 2.x Linux server (in a container)
* NGINX 1.31 or higher
* Prometheus 3.17.x
* Grafana 12.x
* MongoDB 7.x

The architecture diagram is here: [Architecture](./architecture/README.md).