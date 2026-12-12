# Obsivium Setup

A collection of device layout images and a packaged IPsys server deployment for Proxmox. This repository currently stores reference assets and a ZIP distribution rather than an unpacked application source tree.

## Contents

| File | Purpose |
| --- | --- |
| `phone_technical_grid.png` | Phone layout reference image. |
| `mac_technical_grid.png` | Mac layout reference image. |
| `IPsys-2.1.1-Proxmox-Server.zip` | IPsys 2.1.1 server, web assets, and Debian VM/LXC deployment files. |

## Layout references

### Phone

![Phone layout reference](phone_technical_grid.png)

### Mac

![Mac layout reference](mac_technical_grid.png)

## Explore the server package

```sh
git clone https://github.com/Obsivium/Obsivium-Setup.git
cd Obsivium-Setup
unzip IPsys-2.1.1-Proxmox-Server.zip -d ipsys-server
```

Read `ipsys-server/README-TR.md` and `ipsys-server/proxmox/README-TR.md` for the bundled Turkish documentation. The archive includes the Python server, website assets, Docker Compose files, systemd configuration, and Debian installation scripts. The top-level bundled guide mentions a Windows Control Center, but that `.bat` file is not included in this archive; use the Proxmox instructions for this package.

## Proxmox deployment

The bundled guide recommends a separate Debian VM with Docker Compose, starting at 1 vCPU, 1 GB RAM, and 8 GB disk. Copy the extracted package into that VM, review the installation script, then follow its documented flow:

```sh
cd ipsys-server/proxmox
cp .env.example .env
# Edit .env for your public URL and deployment settings.
chmod +x install-debian-vm.sh backup.sh
sudo ./install-debian-vm.sh
```

Check `http://VM-IP:8787/api/v1/health` afterward. A Debian LXC/systemd alternative and optional Cloudflare Tunnel configuration are described in the bundled Proxmox guide. Install inside a VM or container rather than on the Proxmox host itself.

Keep configuration secrets private and back up the application data and encryption key as described in the package documentation.

No repository-level license file is currently included.
