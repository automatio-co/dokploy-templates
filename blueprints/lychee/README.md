# Lychee

Runs [Lychee](https://github.com/LycheeOrg/Lychee) `v8.0.1` —
photo management/gallery — web UI on port 8000 (FrankenPHP; v7 moved
from port 80), with a queue worker from the same image
(`LYCHEE_MODE=worker`) and MariaDB 11.8 in-stack. `APP_KEY` and the
database password are generated; uploads/logs/tmp are named volumes.

## Authentication / first run

The first start makes the administrator's account before the gallery is
reachable. Sign in with `admin_username` (`admin`) and the generated
`admin_password` from the environment settings, and change the password in
your profile. Nobody else can create an account; the administrator adds users.
