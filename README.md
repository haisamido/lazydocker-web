# lazydocker-web

Runs [lazydocker-web](https://hub.docker.com/r/lifailon/lazydocker-web) behind an nginx Docker socket proxy.

## Usage

Requires [Task](https://taskfile.dev) and Docker.

```bash
task up        # Start services (force-recreates containers), UI at http://localhost:3333
task down      # Stop and remove services
task restart   # down + up
task update    # Pull latest images and recreate services
task ps        # Show service status
task logs      # Follow logs (task logs -- lazydocker-web)
task clean     # Remove containers, volumes, and images
task --list    # List all tasks
```

Default login is `admin` / `admin` (set in `compose.yaml`).
