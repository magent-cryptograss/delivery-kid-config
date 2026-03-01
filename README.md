# delivery-kid-config

Configuration and deployment for **delivery-kid**, the IPFS/BitTorrent pinning and seeding server for Cryptograss music distribution.

## What is delivery-kid?

A dedicated server that:
- Runs an IPFS node for hosting music releases
- Pins content to ensure availability
- Seeds torrents for BitTorrent distribution
- Provides a simple API for the `delivery-driver` CLI to push releases

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  delivery-kid server                                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   IPFS      │  │  Pinning    │  │  Torrent    │     │
│  │   Node      │  │  Service    │  │  Seeder     │     │
│  │  (kubo)     │  │  (Node.js)  │  │  (aria2)    │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│         │                │                │              │
│         └────────────────┼────────────────┘              │
│                          │                               │
│                    ┌─────┴─────┐                        │
│                    │  Caddy    │                        │
│                    │  Reverse  │                        │
│                    │  Proxy    │                        │
│                    └───────────┘                        │
│                          │                               │
└──────────────────────────┼──────────────────────────────┘
                           │
                      Public Internet
                           │
                    delivery-driver CLI
                    (uploads releases)
```

## Services

### IPFS Node (kubo)
- Stores and serves content
- Gateway for public access
- API for adding/pinning content

### Pinning Service
- HTTP API for authenticated uploads
- Handles `delivery-driver` requests
- Manages Pinata backup pinning

### Torrent Seeder (aria2)
- Seeds .torrent files created by delivery-driver
- Ensures BitTorrent availability

## Deployment

### Prerequisites
- Ubuntu 22.04+ server
- Ansible installed locally
- SSH access to server

### Deploy

```bash
cd ansible
ansible-playbook -i inventory.yml site.yml
```

## Configuration

Copy `ansible/inventory.yml.example` to `ansible/inventory.yml` and configure:
- Server IP/hostname
- Domain names
- Pinata API credentials (optional)

## Related

- [delivery-driver](https://github.com/magent-cryptograss/delivery-driver) - CLI tool for creating releases
