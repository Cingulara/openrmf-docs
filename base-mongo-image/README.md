# Database Image for OpenRMF MongoDB with non root user

Make the mongo DB latest Jammy (Ubuntu) with a non-root user

## Create the base image to use in all the APIs
First setup a multi-platform builder if you have not done so like this:

```
docker buildx create --name multiarch-builder --driver docker-container --bootstrap --use
```

Then do a build to make both architectures like this: 
```
docker buildx build --platform linux/amd64,linux/arm64 --no-cache -t docker.io/cingulara/mongo:7.0.50-jammy-nonroot --push .
```