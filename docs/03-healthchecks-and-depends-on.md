# Health checks and startup dependencies

The Compose deployment uses health checks to distinguish a running container from
an application that is ready to serve traffic.

## Health checks

- **Database:** `mysqladmin ping` checks that MySQL is accepting connections.
- **Backend:** `GET /health` returns HTTP 200 after Sequelize has synchronized the
  database and the Express server has started. It returns HTTP 503 before then.
  Compose probes this endpoint from inside the backend container.
- **Frontend:** Nginx must successfully serve
  `/assets/css/style.css` from the static frontend image.
- **Reverse proxy:** Nginx must successfully retrieve `/health` through its
  backend route, verifying the proxy-to-backend path as well as backend
  readiness.

## Startup dependency order

1. MySQL starts and becomes healthy.
2. The backend waits for healthy MySQL, then starts and becomes healthy after
   database initialization.
3. The frontend starts independently and becomes healthy once Nginx can serve
   its CSS asset.
4. The reverse proxy waits for both the frontend and backend to become healthy.
   It is the only service that publishes a host port.

The schema and seed scripts are mounted into MySQL's initialization directory.
MySQL runs them when initializing an empty `db_data` volume; changing those
scripts does not rerun them against an already-initialized volume.

## Reverse-proxy logs

The reverse proxy writes timestamped Nginx `combined` access logs to
`logs/proxy/access.log` and warning-or-higher error logs to
`logs/proxy/error.log` on the host. Compose bind-mounts this directory at
`/var/log/nginx` in the proxy container. Access logs use Nginx's built-in text
format rather than JSON.
