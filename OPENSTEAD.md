# Openstead Realtime

The `openstead` branch builds the Realtime engine used by Openstead. Keep the native WebSocket protocol, tenant migrations, authorization and SDK compatibility intact. The platform pins a full commit and verifies the running image's OCI source/revision labels.

```sh
revision=$(git rev-parse HEAD)
docker build --build-arg VCS_REF="$revision" -t "ghcr.io/opensteadhq/realtime:sha-$revision" .
```

The Openstead workflow publishes commit-addressed images using GitHub Actions' built-in token. Publishing an image is separate from production deployment.
