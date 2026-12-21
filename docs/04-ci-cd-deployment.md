# CI/CD deployment

The GitHub Actions workflow at `.github/workflows/sync-vm.yml` runs on pushes to
`main` and updates the VM checkout at `/home/ubuntu/theepicbook/` using
`git pull --ff-only origin main`. Before pulling, it saves VM-only untracked and
ignored files; afterward it restores those files only when the updated repo
does not contain the same path. Thus VM-specific files such as local
configuration are retained without overwriting files supplied by the repo.
The workflow at `.github/workflows/deploy.yml` runs only after that sync
workflow completes successfully. It builds the production backend and
frontend images from the same triggering commit, pushes them to GitHub
Container Registry (GHCR), and tags each image with its full commit SHA. The
deployment uses those immutable tags; it does not deploy a mutable `latest`
tag.

## Required GitHub Actions secrets

Configure these repository secrets before merging changes to `main`:

- `VM_HOST`: VM hostname or IP address.
- `VM_USER`: SSH user allowed to run Docker Compose on the VM.
- `VM_SSH_PRIVATE_KEY`: private SSH key for that user.
- `VM_SSH_KNOWN_HOSTS`: trusted `known_hosts` entry for the VM, obtained and
  verified out-of-band.
- `VM_SSH_PORT`: optional SSH port; defaults to `22`.
- `GHCR_PULL_USERNAME`: GHCR account used by the VM to pull the images.
- `GHCR_PULL_TOKEN`: read-only GHCR token for that account.
- `PUBLIC_HEALTH_URL`: externally reachable URL for the reverse proxy's
  `/health` endpoint, for example `https://books.example.com/health`.

The VM must have the repository checked out on the `main` branch at
`/home/ubuntu/theepicbook/`, and its Git remote must be configured to
authenticate to GitHub for `git pull`. Docker Compose must be installed, the
required backend `.env` file must be in that directory, and `VM_USER` must have
permission to access the checkout and run Docker. The VM's public firewall must
allow the reverse-proxy port and the health URL must resolve to the deployed
service.

The workflows verify the VM host key against `VM_SSH_KNOWN_HOSTS`. Once the VM
checkout is synchronized, deployment logs in to GHCR over SSH, pulls the
SHA-tagged backend and frontend images, and restarts the stack with
`docker compose up -d --no-build`. It then retries the public health endpoint
to allow the services to become ready. The Docker Compose file uses
`BACKEND_IMAGE` and `FRONTEND_IMAGE` when provided, while retaining local image
names for developer builds.
