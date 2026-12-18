# CI/CD deployment

The GitHub Actions workflow at `.github/workflows/deploy.yml` runs on pushes to
`main`. It builds the production backend and frontend images, pushes them to
GitHub Container Registry (GHCR), and tags each image with the full commit SHA.
The deployment uses those immutable tags; it does not deploy a mutable `latest`
tag.

## Required GitHub Actions secrets

Configure these repository secrets before merging changes to `main`:

- `VM_HOST`: VM hostname or IP address.
- `VM_USER`: SSH user allowed to run Docker Compose on the VM.
- `VM_SSH_PRIVATE_KEY`: private SSH key for that user.
- `VM_SSH_KNOWN_HOSTS`: trusted `known_hosts` entry for the VM, obtained and
  verified out-of-band.
- `VM_APP_DIR`: absolute path on the VM containing this repository checkout,
  `docker-compose.yml`, and the backend `.env` file.
- `VM_SSH_PORT`: optional SSH port; defaults to `22`.
- `GHCR_PULL_USERNAME`: GHCR account used by the VM to pull the images.
- `GHCR_PULL_TOKEN`: read-only GHCR token for that account.
- `PUBLIC_HEALTH_URL`: externally reachable URL for the reverse proxy's
  `/health` endpoint, for example `https://books.example.com/health`.

The VM must have Docker Compose installed, the required backend `.env` file in
the application directory, and permission to run Docker. The VM's public
firewall must allow the reverse-proxy port and the health URL must resolve to
the deployed service.

The workflow verifies the VM host key against `VM_SSH_KNOWN_HOSTS`, logs in to
GHCR over the encrypted SSH connection, pulls the SHA-tagged backend and
frontend images, and restarts the stack with `docker compose up -d --no-build`.
It then retries the public health endpoint to allow the services to become
ready. The Docker Compose file uses `BACKEND_IMAGE` and `FRONTEND_IMAGE` when
provided, while retaining local image names for developer builds.
