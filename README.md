# Express behind Nginx

This Docker Compose example exposes an Express service directly on port 3000 and through an Nginx reverse proxy on port 80. The proxy reads `nginx.conf` from the repository.

## Try it locally

With Docker Compose installed and both ports free, run the following commands from the project root.

```sh
docker compose up -d --build
curl -i http://localhost:3000/
curl -i http://localhost/
docker compose logs nginx node-app
docker compose down
```

Compare the responses to check that requests reach the same application. If the direct request succeeds and the proxy fails, check the upstream in `nginx.conf` against the Compose service name and container port.
