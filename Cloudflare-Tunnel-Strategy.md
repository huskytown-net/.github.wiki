# Granular GitOps: Native Docker Provider Approach

## 1. The Concept

Instead of external scripts, we use the **Terraform Docker Provider** to connect to your remote server via SSH.

1. **Coolify** deploys your apps with specific **Docker Labels**.

2. **OpenTofu/Terraform** connects to the server, finds containers with `tf.expose=true`, and reads their labels.

3. **OpenTofu** dynamically configures Cloudflare DNS and Zero Trust based on that live data.

| Feature | Description | 
| :--- | :--- | 
| **Source of Truth** | The `labels` inside your `docker-compose.yml` (managed by Coolify). | 
| **Connection** | Terraform connects to `ssh://user@your-homelab-ip` or `tcp://` (via Proxy). | 
| **Automation** | Running `tofu apply` syncs your infrastructure to match your running containers. | 

## 2. Prerequisites

1. **SSH Access:** The machine running OpenTofu must have SSH key access to your Homelab server (e.g., `ssh user@192.168.1.50` works without a password).

2. **User Permissions:** The SSH user must be in the `docker` group on the server.

## 3. Terraform Configuration

We replace the static variable definitions with dynamic lookups.

### A. Configure the Providers

We need the Docker provider to inspect your remote server.

```hcl
# providers.tf

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
  # OPTION 1: Connect via SSH (Easiest, but gives root-equivalent access)
  # host = "ssh://user@192.168.1.50"
  
  # OPTION 2: Connect via Socket Proxy (Secure, Read-Only)
  host = "tcp://192.168.1.50:2375"
}
```

### B. Fetch Data from Running Containers

We use a `data` source to find all containers that have the label `tf.expose=true`.

```hcl
# data.tf

data "docker_containers" "exposed_apps" {
  filter {
    name   = "label"
    values = ["tf.expose=true"]
  }
}
```

### C. Transform Labels into Configuration

This is the logic core. We use a `locals` block to parse the raw labels from the Docker containers into a clean map that our Cloudflare resources can understand.

```hcl
# locals.tf

locals {
  # Transform the list of containers into a map keyed by hostname
  external_apps = {
    for c in data.docker_containers.exposed_apps.containers :
    c.labels["tf.hostname"] => {
      # Construct the service URL (assuming cloudflared can reach host.docker.internal)
      # Defaults to port 80 if tf.port is missing
      service_url = "http://host.docker.internal:${lookup(c.labels, "tf.port", "80")}"
      
      # Parse Auth Boolean
      auth_enabled = lookup(c.labels, "tf.auth", "false") == "true"
      
      # Parse CSV list of users
      allowed_emails = compact(split(",", lookup(c.labels, "tf.users", "")))
    }
  }
}
```

### D. Dynamic Resources (Updated)

These resources now reference `local.external_apps` instead of `var.external_apps`.

```hcl
# tunnel.tf

# 1. Dynamic Tunnel Ingress
resource "cloudflare_zero_trust_tunnel_cloudflared_config" "homelab_config" {
  tunnel_id  = cloudflare_zero_trust_tunnel_cloudflared.homelab.id
  account_id = var.cloudflare_account_id

  config {
    dynamic "ingress_rule" {
      for_each = local.external_apps
      content {
        hostname = "${ingress_rule.key}.huskytown.net"
        service  = ingress_rule.value.service_url
      }
    }

    # Catch-all
    ingress_rule {
      service = "http_status:404"
    }
  }
}

# 2. Dynamic DNS Records
resource "cloudflare_record" "app_dns" {
  for_each = local.external_apps

  zone_id = var.cloudflare_zone_id
  name    = each.key
  value   = cloudflare_zero_trust_tunnel_cloudflared.homelab.id
  type    = "CNAME"
  proxied = true
}

# 3. Dynamic Zero Trust Policy
resource "cloudflare_zero_trust_access_application" "protected_app" {
  # Filter only apps where auth_enabled is true
  for_each = { for k, v in local.external_apps : k => v if v.auth_enabled }

  zone_id          = var.cloudflare_zone_id
  name             = "Access Policy: ${each.key}"
  domain           = "${each.key}.huskytown.net"
  session_duration = "24h"
}

resource "cloudflare_zero_trust_access_policy" "email_policy" {
  for_each = { for k, v in local.external_apps : k => v if v.auth_enabled }

  application_id = cloudflare_zero_trust_access_application.protected_app[each.key].id
  zone_id        = var.cloudflare_zone_id
  name           = "Allow Specific Emails"
  precedence     = 1
  decision       = "allow"

  include {
    email = each.value.allowed_emails
  }
}
```

## 4. How to Use

### Step 1: Deploy App in Coolify

In your `docker-compose.yml`, add the labels. You don't need to touch Terraform yet.

```yaml
services:
  grafana:
    image: grafana/grafana
    labels:
      - "tf.expose=true"
      - "tf.hostname=grafana"
      - "tf.port=3000"
      - "tf.auth=true"
      - "tf.users=admin@huskytown.net"
```

### Step 2: Apply Infrastructure

Run OpenTofu. It will connect to the server, see the new "Grafana" container, and generate the Cloudflare configuration.

```bash
tofu plan
# Output:
#  + cloudflare_record.app_dns["grafana"]
#  + cloudflare_zero_trust_access_application.protected_app["grafana"]
#  ~ cloudflare_zero_trust_tunnel_cloudflared_config.homelab_config (update ingress)

tofu apply
```

## 5. Security Hardening: Docker Socket Proxy

For improved security, avoid using SSH/Root access. Instead, deploy a **Socket Proxy** that allows Terraform to *Read* container labels but blocks it from *Writing* (creating/destroying) containers.

### A. Deploy the Proxy

Add this stack to your Coolify or Docker host (e.g., in a `security` stack).

```yaml
services:
  docker-socket-proxy:
    image: tecnativa/docker-socket-proxy
    container_name: docker-socket-proxy
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro # Mount socket Read-Only
    ports:
      - "2375:2375" # Expose TCP port (Ensure this is firewall protected!)
    environment:
      # ENABLE access to specific endpoints
      CONTAINERS: 1  # Allow GET /containers
      
      # DISABLE everything else (Principle of Least Privilege)
      AUTH: 0
      BUILD: 0
      COMMIT: 0
      CONFIGS: 0
      DISTRIBUTION: 0
      EXEC: 0
      IMAGES: 0
      INFO: 0
      NETWORKS: 0
      NODES: 0
      PLUGINS: 0
      SERVICES: 0
      SESSION: 0
      SWARM: 0
      SYSTEM: 0
      TASKS: 0
      VOLUMES: 0
      SECRETS: 0
      POST: 0 # Block all POST requests (No creating containers)
      DELETE: 0 # Block all DELETE requests (No removing containers)
```

### B. Update Terraform Provider

Point Terraform to the proxy port instead of SSH.

```hcl
provider "docker" {
  host = "tcp://192.168.1.50:2375"
}
```

Now, even if your Terraform environment is compromised, it cannot destroy your homelab services.
