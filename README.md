# homelab-ansible

All my configuration for my homelab platform lives here. This includes Ansible config for the hypervisor and its three VMs, virtual bridges and nftables for the management, services and lab zones, Tailscale and Pi-hole split DNS for private access, and Traefik and Cloudflare for the few public services. Terraform manages the Cloudflare tunnel and its public records. Each role installs one piece of software and takes everything host-specific from the inventory.
