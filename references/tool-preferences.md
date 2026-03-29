# Infrastructure Tool Preferences

This document defines the standard tool choices and practices for infrastructure work. All skills, scripts, and automation should follow these preferences unless there's a specific, documented reason to deviate.

**Foundation:** These tool choices flow from our organizational philosophy documented in **`commanders-intent.md`**. Read that document first to understand the "why" behind these technical decisions.

## Philosophy

These tool choices prioritize:

- **Security**: Rootless containers, network isolation, minimal attack surface
- **Simplicity**: Single-purpose tools that do one thing well
- **Composability**: Tools that work together via standard protocols
- **Modern practices**: eBPF observability, declarative configuration, infrastructure as code

## Container Runtime

### Always use Podman, never Docker

**Rationale:**

- **Rootless by default**: Podman runs containers as non-root users, reducing security risks
- **Daemonless**: No central daemon to attack or manage, each container is a separate process
- **OCI compliant**: Full compatibility with Docker images and docker-compose files
- **Drop-in replacement**: `alias docker=podman` works for most workflows
- **Better systemd integration**: Native support for running containers as systemd services

**Common commands:**

```bash
# Run a container
podman run -d --name myapp -p 8080:8080 myapp:latest

# Run rootless
podman run --userns=keep-id myapp:latest

# Build an image
podman build -t myapp:latest .

# Convert Docker Compose to Podman
podman-compose up -d

# Generate systemd service
podman generate systemd --new --files --name myapp

# List containers
podman ps -a

# Inspect container
podman inspect myapp

# View logs
podman logs -f myapp
```

**Standard practices:**

- Always run rootless containers unless absolutely necessary
- Use `podman-compose` for multi-container applications
- Generate systemd units for production deployments
- Use podman pods for grouping related containers
- Set resource limits (`--memory`, `--cpus`)

**Configuration:**

```bash
# ~/.config/containers/storage.conf
[storage]
driver = "overlay"
runroot = "/run/user/1000/containers"
graphroot = "/home/user/.local/share/containers/storage"

# Enable user namespaces
sudo sysctl kernel.unprivileged_userns_clone=1
```

See `docker-to-podman.md` for detailed migration guide.

## Service Discovery

### Always use CoreDNS for service discovery

**Rationale:**

- **Kubernetes-native**: Same DNS server used in Kubernetes
- **Plugin architecture**: Highly extensible with plugins
- **Performance**: Fast, lightweight, modern Go implementation
- **Flexible**: Supports multiple DNS backends, forwarding, caching
- **Simple configuration**: Single Corefile for all DNS logic

**Common commands:**

```bash
# Run CoreDNS
coredns -conf Corefile

# Run in container
podman run -d --name coredns \
  -v $(pwd)/Corefile:/Corefile:ro \
  -p 53:53/udp \
  coredns/coredns -conf /Corefile

# Reload configuration
kill -SIGUSR1 $(pidof coredns)
```

**Standard Corefile:**

```config
.:53 {
    # Forward to upstream DNS
    forward . 8.8.8.8 8.8.4.4

    # Cache responses
    cache 30

    # Log queries
    log

    # Error handling
    errors
}

# Service discovery zone
services.local:53 {
    # File-based DNS records
    file /etc/coredns/services.db

    # Reload on changes
    reload 10s

    log
    errors
}
```

**Standard practices:**

- Use `.local` suffix for service discovery zones
- Maintain service DNS records in version control
- Enable logging for debugging
- Set appropriate TTL values (30s for dynamic services)
- Use forwarding for external DNS queries

**Service records format:**

```dns
$ORIGIN services.local.
@   IN  SOA ns.services.local. admin.services.local. (
        2024010301 ; serial
        3600       ; refresh
        600        ; retry
        86400      ; expire
        60 )       ; minimum TTL

    IN  NS  ns.services.local.

api         IN  A       10.88.0.10
api         IN  TXT     "service=api version=v1"
database    IN  A       10.88.0.11
cache       IN  A       10.88.0.12
```

## Reverse Proxy

### Always use Caddy for reverse proxy and load balancing

**Rationale:**

- **Automatic HTTPS**: Free TLS certificates via Let's Encrypt, automatically renewed
- **Simple configuration**: Caddyfile is intuitive and minimal
- **Modern HTTP/2 and HTTP/3**: Built-in support, no extra configuration
- **Reverse proxy built-in**: No need for separate tools
- **Zero-downtime reloads**: Configuration changes without dropping connections

**Common commands:**

```bash
# Run Caddy
caddy run --config Caddyfile

# Run in container
podman run -d --name caddy \
  -v $(pwd)/Caddyfile:/etc/caddy/Caddyfile:ro \
  -v caddy_data:/data \
  -p 80:80 -p 443:443 \
  caddy:latest

# Reload configuration
caddy reload --config Caddyfile

# Format Caddyfile
caddy fmt --overwrite Caddyfile

# Validate configuration
caddy validate --config Caddyfile
```

**Standard Caddyfile:**

```config
# Global options
{
    # Email for Let's Encrypt
    email admin@example.com

    # Use staging for testing
    # acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
}

# API service
api.example.com {
    # Reverse proxy to service
    reverse_proxy api.services.local:8080

    # Health check
    health_path /health
    health_interval 10s

    # Logging
    log {
        output file /var/log/caddy/api.log
        format json
    }

    # Rate limiting
    rate_limit {
        zone api
        key {remote_host}
        events 100
        window 1m
    }
}

# Load balancer
lb.example.com {
    reverse_proxy {
        # Multiple backends
        to backend1.services.local:8080
        to backend2.services.local:8080
        to backend3.services.local:8080

        # Health checks
        health_uri /health
        health_interval 10s
        health_timeout 5s

        # Load balancing policy
        lb_policy round_robin
    }
}

# Static site
www.example.com {
    root * /var/www/html
    file_server
    encode gzip
}
```

**Standard practices:**

- Always enable automatic HTTPS in production
- Use DNS-based service names (via CoreDNS)
- Enable structured logging (JSON format)
- Configure health checks for upstreams
- Use rate limiting for public APIs
- Group related services in same Caddyfile

## Network

### Always use wireguard for network isolation and VPNs

**Rationale:**

- **Modern cryptography**: ChaCha20, Poly1305, Curve25519
- **Minimal attack surface**: ~4,000 lines of code (vs OpenVPN's 100,000+)
- **Performance**: Kernel-level implementation, extremely fast
- **Simple configuration**: Just public/private keypairs and IP addresses
- **Roaming friendly**: Handles IP changes seamlessly
- **Cross-platform**: Linux kernel, Windows, macOS, mobile

**Common commands:**

```bash
# Generate keypair
wg genkey | tee privatekey | wg pubkey > publickey

# Create wireguard interface
sudo ip link add dev wg0 type wireguard
sudo ip address add dev wg0 10.88.0.1/24
sudo wg set wg0 private-key ./privatekey
sudo ip link set up dev wg0

# Configure wireguard
sudo wg setconf wg0 /etc/wireguard/wg0.conf

# Quick start/stop
sudo wg-quick up wg0
sudo wg-quick down wg0

# Show status
sudo wg show wg0

# Show active connections
sudo wg show wg0 endpoints
```

**Standard configuration (`/etc/wireguard/wg0.conf`):**

```ini
[Interface]
# Local private key
PrivateKey = <server-private-key>

# Local IP address
Address = 10.88.0.1/24

# Listen port
ListenPort = 51820

# Firewall rules
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
# Client public key
PublicKey = <client-public-key>

# Allowed IPs for this peer
AllowedIPs = 10.88.0.2/32

# Keep connection alive
PersistentKeepalive = 25
```

**Standard practices:**

- Use `10.88.0.0/24` range for wireguard networks
- Keep private keys secure, never in version control
- Use short keepalive (25s) for NAT traversal
- Document peer mappings (IP → purpose)
- Use wireguard for container network isolation
- Enable IP forwarding: `sysctl net.ipv4.ip_forward=1`

**Container network isolation:**

```bash
# Create wireguard pod network
podman network create --subnet 10.88.0.0/24 wgnet

# Run container in isolated network
podman run -d --network wgnet myapp:latest
```

## Monitoring

### Always use eBPF-based monitoring tools

**Rationale:**

- **Kernel-level visibility**: See everything without instrumentation
- **Low overhead**: ~1-2% CPU overhead, minimal memory
- **No code changes**: Monitor applications without modification
- **Rich data**: System calls, network packets, file I/O, etc.
- **Security**: Cannot crash the kernel, sandboxed execution
- **Modern standard**: The future of Linux observability

**Recommended tools:**

- **bpftrace**: Dynamic tracing, one-liners for debugging
- **BCC tools**: Pre-built observability scripts
- **Cilium/Hubble**: Network observability for containers
- **Falco**: Runtime security monitoring

**Common commands:**

```bash
# Install eBPF tools
sudo apt-get install bpfcc-tools linux-headers-$(uname -r)

# Trace system calls
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'

# Monitor file opens
sudo opensnoop-bpfcc

# Monitor network connections
sudo tcpconnect-bpfcc

# Monitor process execution
sudo execsnoop-bpfcc

# Monitor disk I/O
sudo biosnoop-bpfcc

# Container-specific monitoring
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* /cgroup == "docker/<container-id>"/ { @[probe] = count(); }'
```

**Standard bpftrace scripts:**

```bash
# Monitor HTTP requests (port 8080)
sudo bpftrace -e '
kprobe:tcp_sendmsg /arg2 == 8080/ {
    printf("%s sent HTTP request\n", comm);
}'

# Monitor container resource usage
sudo bpftrace -e '
tracepoint:cgroup:cgroup_attach_task {
    printf("Container: %s, PID: %d\n", str(args->cgroup_path), args->pid);
}'

# Track slow file operations
sudo bpftrace -e '
kprobe:vfs_read,
kprobe:vfs_write {
    @start[tid] = nsecs;
}

kretprobe:vfs_read,
kretprobe:vfs_write /@start[tid]/ {
    $duration_us = (nsecs - @start[tid]) / 1000;
    if ($duration_us > 10000) {
        printf("%s took %d us on %s\n", comm, $duration_us, str(arg0));
    }
    delete(@start[tid]);
}'
```

**Standard practices:**

- Use eBPF for debugging, not continuous monitoring (use Prometheus for that)
- Combine with traditional metrics (CPU, memory, network)
- Use `bpftrace` for one-off investigations
- Use BCC tools for pre-built monitoring
- Monitor containers at cgroup level
- Use Falco for security events

**Integration with Podman:**

```bash
# Get container cgroup path
CGROUP=$(podman inspect myapp --format '{{.State.CgroupPath}}')

# Monitor container with eBPF
sudo bpftrace -e "tracepoint:syscalls:sys_enter_* /cgroup == \"$CGROUP\"/ { @[probe] = count(); }"
```

## Standard Tagging and Labeling

All containers must include these labels:

```yaml
labels:
  # Service identification
  service.name: "api-server"
  service.version: "v1.2.3"
  service.environment: "production"

  # Service discovery
  service.discovery.enabled: "true"
  service.discovery.port: "8080"
  service.discovery.health_path: "/health"

  # Reverse proxy
  service.proxy.enabled: "true"
  service.proxy.domain: "api.example.com"
  service.proxy.protocol: "http"

  # Monitoring
  service.monitoring.enabled: "true"
  service.monitoring.metrics_port: "9090"
  service.monitoring.metrics_path: "/metrics"

  # Network
  service.network.isolated: "true"
  service.network.wireguard: "wg0"

  # Ownership
  service.owner: "platform-team"
  service.repository: "github.com/org/api-server"
```

**Why these labels matter:**

- **Automation**: Scripts can discover services programmatically
- **Documentation**: Labels are self-documenting
- **Monitoring**: Prometheus/Grafana can use labels for grouping
- **Service mesh**: Enables automatic configuration of Caddy/CoreDNS

## Standard Compose Template

```yaml
version: '3.8'

services:
  api:
    image: myapp:latest
    container_name: api-server

    # Labels (see above)
    labels:
      service.name: "api-server"
      service.discovery.enabled: "true"
      service.discovery.port: "8080"
      service.proxy.enabled: "true"
      service.proxy.domain: "api.example.com"

    # Network
    networks:
      - wgnet

    # Ports (internal only, Caddy handles external)
    expose:
      - "8080"

    # Health check
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

    # Resources
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M

    # Restart policy
    restart: unless-stopped

    # Logging
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

    # Environment
    environment:
      - SERVICE_NAME=api-server
      - LOG_LEVEL=info

    # Volumes
    volumes:
      - ./data:/data
      - ./config:/config:ro

networks:
  wgnet:
    driver: bridge
    ipam:
      config:
        - subnet: 10.88.0.0/24
```

## Quick Reference

| Component | Tool | Config File | Port | Purpose |
| --- | --- | --- | --- | --- |
| Containers | Podman | `~/.config/containers/` | - | Run containers rootless |
| DNS | CoreDNS | `Corefile` | 53 | Service discovery |
| Proxy | Caddy | `Caddyfile` | 80, 443 | Reverse proxy, TLS |
| Network | wireguard | `/etc/wireguard/wg0.conf` | 51820 | Network isolation |
| Monitoring | eBPF | bpftrace scripts | - | Observability |

## Common Workflows

### Deploy New Service

1. Build container image with Podman
2. Add DNS record to CoreDNS zone file
3. Add reverse_proxy block to Caddyfile
4. Deploy container with proper labels
5. Verify service discovery: `dig api.services.local`
6. Verify proxy: `curl https://api.example.com`
7. Monitor with eBPF: `sudo execsnoop-bpfcc`

### Debug Service Issues

1. Check container logs: `podman logs -f myapp`
2. Check DNS resolution: `dig api.services.local @localhost`
3. Check Caddy proxy: `caddy validate --config Caddyfile`
4. Check network: `sudo wg show wg0`
5. Trace system calls: `sudo execsnoop-bpfcc | grep myapp`
6. Monitor file I/O: `sudo opensnoop-bpfcc -p $(podman inspect myapp --format '{{.State.Pid}}')`

### Update Service

1. Build new image: `podman build -t myapp:v2 .`
2. Test locally: `podman run --rm myapp:v2`
3. Stop old container: `podman stop myapp`
4. Start new container: `podman run -d --name myapp myapp:v2`
5. Reload Caddy if config changed: `caddy reload`
6. Reload CoreDNS if DNS changed: `kill -SIGUSR1 $(pidof coredns)`
7. Monitor for issues: `podman logs -f myapp`

## Further Reading

- **`docker-to-podman.md`**: Detailed Docker to Podman migration guide
- **`standard-practices.md`**: Additional best practices and conventions
- **`architecture-principles.md`**: System design principles and patterns
