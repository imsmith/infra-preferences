# Docker to Podman Migration Guide

This guide helps you transition from Docker to Podman, covering command equivalents, architectural differences, and migration strategies.

## Why Migrate to Podman?

**Security:**

- Rootless containers by default (Docker requires complex setup)
- No daemon running as root (eliminates single point of failure)
- Better isolation via user namespaces

**Compatibility:**

- Drop-in replacement for most Docker commands
- Compatible with Docker images and Dockerfiles
- Works with docker-compose files (via podman-compose)

**Integration:**

- Native systemd integration
- Better suited for running containers as services
- OCI-compliant, works with Kubernetes manifests

## Command Equivalents

### Basic Commands

| Docker | Podman | Notes |
| --- | --- | --- |
| `docker run` | `podman run` | Identical syntax |
| `docker ps` | `podman ps` | Identical output |
| `docker images` | `podman images` | Identical output |
| `docker pull` | `podman pull` | Identical syntax |
| `docker push` | `podman push` | Identical syntax |
| `docker build` | `podman build` | Identical syntax |
| `docker exec` | `podman exec` | Identical syntax |
| `docker logs` | `podman logs` | Identical syntax |
| `docker inspect` | `podman inspect` | Identical syntax |
| `docker rm` | `podman rm` | Identical syntax |
| `docker rmi` | `podman rmi` | Identical syntax |
| `docker stop` | `podman stop` | Identical syntax |
| `docker start` | `podman start` | Identical syntax |

### Docker Compose

| Docker Compose | Podman | Notes |
| --- | --- | --- |
| `docker-compose up` | `podman-compose up` | Install podman-compose first |
| `docker-compose down` | `podman-compose down` | - |
| `docker-compose ps` | `podman-compose ps` | - |
| `docker-compose logs` | `podman-compose logs` | - |

### Docker Daemon Commands (No Direct Equivalent)

| Docker | Podman Equivalent | Notes |
| --- | --- | --- |
| `docker system df` | `podman system df` | Works the same |
| `docker system prune` | `podman system prune` | Works the same |
| `docker network ls` | `podman network ls` | Works the same |
| `docker volume ls` | `podman volume ls` | Works the same |

## Alias Setup

For seamless transition, add these to `~/.bashrc` or `~/.zshrc`:

```bash
# Podman aliases for Docker compatibility
alias docker='podman'
alias docker-compose='podman-compose'

# Optional: systemctl shortcuts for Podman
alias podman-restart='systemctl --user restart'
alias podman-status='systemctl --user status'
```

**Note:** The `alias docker=podman` works for 95% of use cases. The remaining 5% are edge cases covered below.

## Key Differences

### 1. No Daemon

**Docker:**

- Central daemon (`dockerd`) runs as root
- All containers managed by daemon
- Daemon crash = all containers stop

**Podman:**

- No daemon, each container is independent process
- Fork-exec model, like running a normal program
- One container crash doesn't affect others

**Migration impact:**

- Can't use `docker context` (no daemon to connect to)
- Better systemd integration (each container = one service)

### 2. Rootless by Default

**Docker:**

```bash
# Requires root or docker group
docker run nginx

# Rootless mode is complex
dockerd-rootless-setuptool.sh install
```

**Podman:**

```bash
# Runs rootless by default
podman run nginx

# No setup needed
```

**Migration impact:**

- Some operations may fail if they require root (mounting certain paths, binding to ports <1024)
- Use `--userns=keep-id` to map your user inside container
- Use port forwarding for ports <1024: `podman run -p 8080:80` (8080 externally, 80 in container)

### 3. Network Differences

**Docker:**

- Default bridge network created automatically
- Containers can communicate by name on same network
- `docker0` bridge interface

**Podman:**

- No default network (rootless containers)
- Use `podman network create` to create networks
- Network namespace per user

**Migration:**

```bash
# Docker (automatic)
docker run --name web nginx
docker run --name app --link web alpine ping web

# Podman (create network first)
podman network create mynet
podman run --name web --network mynet nginx
podman run --name app --network mynet alpine ping web
```

### 4. Volume Differences

**Docker:**

- Volumes managed by daemon
- Located in `/var/lib/docker/volumes/`

**Podman:**

- Volumes managed per user
- Located in `~/.local/share/containers/storage/volumes/`

**Migration:**

```bash
# Create volume (same syntax)
podman volume create mydata

# Use volume (same syntax)
podman run -v mydata:/data nginx

# List volumes
podman volume ls

# Inspect volume location
podman volume inspect mydata
```

### 5. Systemd Integration

**Docker:**

```bash
# Manual systemd unit file
cat > /etc/systemd/system/myapp.service <<EOF
[Unit]
Description=My App

[Service]
ExecStart=/usr/bin/docker run --rm --name myapp myapp:latest
ExecStop=/usr/bin/docker stop myapp

[Install]
WantedBy=multi-user.target
EOF
```

**Podman:**

```bash
# Auto-generate systemd unit
podman create --name myapp myapp:latest
podman generate systemd --new --files --name myapp

# Install for current user
cp container-myapp.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now container-myapp.service
```

**Why better:**

- Automatic generation, no manual unit files
- Proper restart policies
- Better resource management via cgroups

## Migration Strategies

### Strategy 1: Alias and Test (Recommended)

1. Install Podman:

   ```bash
   sudo apt-get install podman podman-compose
   ```

2. Add alias:

   ```bash
   alias docker='podman'
   ```

3. Test your workflows:

   ```bash
   docker run hello-world
   docker-compose up
   ```

4. Fix any issues (see Troubleshooting below)

5. Remove Docker once confident:

   ```bash
   sudo apt-get remove docker-ce docker-ce-cli
   ```

### Strategy 2: Side-by-Side Testing

1. Install Podman without removing Docker

2. Test commands explicitly:

   ```bash
   podman run hello-world  # Test with Podman
   docker run hello-world   # Compare with Docker
   ```

3. Migrate one service at a time

4. Remove Docker when all services work

### Strategy 3: Fresh Start

1. Document all running containers:

   ```bash
   docker ps --format '{{.Names}}: {{.Image}} {{.Command}}' > containers.txt
   ```

2. Export docker-compose files

3. Stop all Docker containers:

   ```bash
   docker stop $(docker ps -aq)
   ```

4. Install Podman, start services with `podman-compose`

5. Remove Docker

## Common Migration Issues

### Issue 1: Port Binding <1024 Fails

**Problem:**

```bash
podman run -p 80:80 nginx
Error: rootless port cannot be less than 1024
```

**Solution:**

```bash
# Option 1: Use higher port externally
podman run -p 8080:80 nginx

# Option 2: Use reverse proxy (recommended)
podman run -p 8080:80 nginx
# Let Caddy handle 80→8080 forwarding

# Option 3: Enable rootless port binding
sudo sysctl net.ipv4.ip_unprivileged_port_start=80
```

### Issue 2: DNS Resolution in Containers

**Problem:**

```bash
podman run alpine ping google.com
ping: bad address 'google.com'
```

**Solution:**

```bash
# Option 1: Use host DNS
podman run --dns=8.8.8.8 alpine ping google.com

# Option 2: Fix CNI config
cat > ~/.config/cni/net.d/87-podman-bridge.conflist <<EOF
{
  "cniVersion": "0.4.0",
  "name": "podman",
  "plugins": [
    {
      "type": "bridge",
      "bridge": "cni-podman0",
      "isGateway": true,
      "ipMasq": true,
      "ipam": {
        "type": "host-local",
        "routes": [{ "dst": "0.0.0.0/0" }],
        "ranges": [[{ "subnet": "10.88.0.0/24", "gateway": "10.88.0.1" }]]
      }
    },
    {
      "type": "portmap",
      "capabilities": { "portMappings": true }
    },
    {
      "type": "firewall"
    },
    {
      "type": "tuning"
    },
    {
      "type": "dnsname",
      "domainName": "dns.podman"
    }
  ]
}
EOF
```

### Issue 3: Docker Socket Not Available

**Problem:**

```bash
# Some tools expect /var/run/docker.sock
docker-compose up
ERROR: Couldn't connect to Docker daemon
```

**Solution:**

```bash
# Option 1: Use podman-compose instead
podman-compose up

# Option 2: Enable Podman socket compatibility
systemctl --user enable --now podman.socket
export DOCKER_HOST=unix:///run/user/$(id -u)/podman/podman.sock

# Option 3: Symlink (rootful only)
sudo ln -s /run/podman/podman.sock /var/run/docker.sock
```

### Issue 4: Container-to-Container Communication

**Problem:**

```bash
# Containers can't talk by name
podman run --name web nginx
podman run --name app alpine ping web
ping: bad address 'web'
```

**Solution:**

```bash
# Create a network first
podman network create mynet

# Run containers on same network
podman run --name web --network mynet nginx
podman run --name app --network mynet alpine ping web
# Works!
```

### Issue 5: User Namespace Mapping

**Problem:**

```bash
# Files created in container have wrong UID
podman run -v $(pwd):/data alpine touch /data/file
ls -l file
-rw-r--r-- 1 100999 100999 0 Jan  1 12:00 file  # Wrong UID!
```

**Solution:**

```bash
# Keep your user ID
podman run --userns=keep-id -v $(pwd):/data alpine touch /data/file
ls -l file
-rw-r--r-- 1 you you 0 Jan  1 12:00 file  # Correct!
```

## Dockerfile Compatibility

**Good news:** Podman uses the same Dockerfile format as Docker.

```dockerfile
FROM alpine:latest
RUN apk add --no-cache nginx
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build with either:

```bash
docker build -t myapp .
# OR
podman build -t myapp .
```

**Differences:**

- Podman supports `VOLUME` instruction better (proper permissions)
- Podman handles multi-stage builds identically
- Buildah offers more control (separate tool, but compatible)

## Docker Compose Migration

**Install podman-compose:**

```bash
pip3 install podman-compose
```

**Your docker-compose.yml works as-is:**

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html

  app:
    build: .
    depends_on:
      - web
```

**Run with podman-compose:**

```bash
podman-compose up -d
podman-compose logs -f
podman-compose down
```

### Alternative: Use Podman pods

```bash
# Create a pod (group of containers)
podman pod create --name myapp -p 8080:80

# Add containers to pod
podman run -d --pod myapp --name web nginx
podman run -d --pod myapp --name app myapp:latest

# All containers in pod share network namespace
# (like docker-compose, but explicit)
```

## Migration Checklist

Before migrating:

- [ ] Document all running Docker containers
- [ ] Export all docker-compose files
- [ ] Back up Docker volumes: `docker volume ls`
- [ ] Note any custom Docker networks: `docker network ls`
- [ ] Check for Docker-specific tooling (CI/CD, monitoring)

Install Podman:

- [ ] Install podman: `sudo apt-get install podman`
- [ ] Install podman-compose: `pip3 install podman-compose`
- [ ] Configure user namespaces: `sudo sysctl kernel.unprivileged_userns_clone=1`
- [ ] Test basic command: `podman run hello-world`

Migrate services:

- [ ] Add alias: `alias docker=podman`
- [ ] Test one service: `podman-compose up`
- [ ] Fix any networking issues (create networks)
- [ ] Fix any port binding issues (use higher ports or Caddy)
- [ ] Generate systemd units for production services
- [ ] Update monitoring/logging (Podman uses different paths)

Verify:

- [ ] All services running: `podman ps`
- [ ] Containers auto-restart: `systemctl --user status container-*`
- [ ] Logs accessible: `podman logs -f <container>`
- [ ] Networking works: containers can talk to each other
- [ ] Volumes persist: data survives container restarts

Clean up:

- [ ] Stop all Docker containers: `docker stop $(docker ps -aq)`
- [ ] Remove Docker: `sudo apt-get remove docker-ce docker-ce-cli`
- [ ] Remove Docker socket: `sudo rm /var/run/docker.sock`
- [ ] Update documentation to mention Podman

## Podman-Specific Features

Features you get with Podman that Docker doesn't have:

### 1. Pods (Kubernetes-like)

```bash
# Create a pod (shared network namespace)
podman pod create --name myapp -p 8080:80

# Add containers to pod
podman run -d --pod myapp --name web nginx
podman run -d --pod myapp --name app myapp:latest

# Containers can talk via localhost
# (Inside 'app' container: curl localhost:80 reaches nginx)
```

### 2. Generate Kubernetes YAML

```bash
# Run your containers with Podman
podman run -d --name web nginx

# Generate Kubernetes YAML
podman generate kube web > web-deployment.yaml

# Deploy to Kubernetes
kubectl apply -f web-deployment.yaml
```

### 3. Auto-update Containers

```bash
# Tag image with auto-update label
podman run -d --name web \
  --label io.containers.autoupdate=registry \
  nginx:latest

# Enable auto-update timer
systemctl --user enable --now podman-auto-update.timer

# Podman checks for image updates daily, restarts containers
```

### 4. Better Systemd Integration

```bash
# Generate systemd unit automatically
podman generate systemd --new --files --name web

# Result: container-web.service
# Install it
cp container-web.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now container-web.service

# Container now starts on boot, managed by systemd
```

## Performance Comparison

**Startup time:**

- Docker: ~2-3 seconds (daemon startup overhead)
- Podman: ~0.5 seconds (direct fork-exec)

**Memory overhead:**

- Docker: ~50-100 MB (dockerd daemon)
- Podman: ~0 MB (no daemon)

**Container runtime:**

- Docker: Same performance (both use runc)
- Podman: Same performance (both use runc)

**Verdict:** Podman is slightly faster for single-container operations, identical for long-running containers.

## When to Use Docker vs Podman

**Use Podman when:**

- Running on Linux servers
- Security is a priority (rootless containers)
- Integrating with systemd
- No daemon overhead acceptable
- Need Kubernetes YAML compatibility

**Use Docker when:**

- Docker Desktop features needed (GUI, easy setup)
- Running on macOS/Windows (Docker Desktop)
- Team is deeply integrated with Docker tooling
- Specific Docker-only features required

**For this infrastructure:** We use Podman for all Linux deployments. Docker only for local development on macOS/Windows if needed.

## Resources

- [Podman official docs](https://docs.podman.io/)
- [Podman vs Docker comparison](https://docs.podman.io/en/latest/Introduction.html)
- [Rootless containers guide](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md)
- [Podman compose](https://github.com/containers/podman-compose)
- [Generate systemd units](https://docs.podman.io/en/latest/markdown/podman-generate-systemd.1.html)

## Quick Command Reference

```bash
# Run container
podman run -d --name myapp -p 8080:80 myapp:latest

# Run rootless
podman run --userns=keep-id myapp:latest

# Create network
podman network create mynet

# Run with network
podman run --network mynet myapp:latest

# Generate systemd unit
podman generate systemd --new --files --name myapp

# Install systemd unit
cp container-myapp.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now container-myapp.service

# Auto-update container
podman run -d --label io.containers.autoupdate=registry myapp:latest
systemctl --user enable --now podman-auto-update.timer

# Generate Kubernetes YAML
podman generate kube myapp > myapp.yaml
```

---

**Summary:** Podman is a drop-in replacement for Docker with better security (rootless), no daemon overhead, and superior systemd integration. The `alias docker=podman` works for 95% of use cases. For production deployments, use Podman with systemd units for best results.
