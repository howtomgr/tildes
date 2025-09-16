# tildes Installation Guide

tildes is a free and open-source open source community. Tildes provides open-source, non-profit community platform

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 2GB minimum
  - Storage: 2GB for data
  - Network: HTTP/HTTPS access
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 80 (default tildes port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install tildes
sudo dnf install -y tildes

# Enable and start service
sudo systemctl enable --now tildes

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
tildes --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install tildes
sudo apt install -y tildes

# Enable and start service
sudo systemctl enable --now tildes

# Configure firewall
sudo ufw allow 80

# Verify installation
tildes --version
```

### Arch Linux

```bash
# Install tildes
sudo pacman -S tildes

# Enable and start service
sudo systemctl enable --now tildes

# Verify installation
tildes --version
```

### Alpine Linux

```bash
# Install tildes
apk add --no-cache tildes

# Enable and start service
rc-update add tildes default
rc-service tildes start

# Verify installation
tildes --version
```

### openSUSE/SLES

```bash
# Install tildes
sudo zypper install -y tildes

# Enable and start service
sudo systemctl enable --now tildes

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
tildes --version
```

### macOS

```bash
# Using Homebrew
brew install tildes

# Start service
brew services start tildes

# Verify installation
tildes --version
```

### FreeBSD

```bash
# Using pkg
pkg install tildes

# Enable in rc.conf
echo 'tildes_enable="YES"' >> /etc/rc.conf

# Start service
service tildes start

# Verify installation
tildes --version
```

### Windows

```bash
# Using Chocolatey
choco install tildes

# Or using Scoop
scoop install tildes

# Verify installation
tildes --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/tildes

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
tildes --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable tildes

# Start service
sudo systemctl start tildes

# Stop service
sudo systemctl stop tildes

# Restart service
sudo systemctl restart tildes

# Check status
sudo systemctl status tildes

# View logs
sudo journalctl -u tildes -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add tildes default

# Start service
rc-service tildes start

# Stop service
rc-service tildes stop

# Restart service
rc-service tildes restart

# Check status
rc-service tildes status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'tildes_enable="YES"' >> /etc/rc.conf

# Start service
service tildes start

# Stop service
service tildes stop

# Restart service
service tildes restart

# Check status
service tildes status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start tildes
brew services stop tildes
brew services restart tildes

# Check status
brew services list | grep tildes
```

### Windows Service Manager

```powershell
# Start service
net start tildes

# Stop service
net stop tildes

# Using PowerShell
Start-Service tildes
Stop-Service tildes
Restart-Service tildes

# Check status
Get-Service tildes
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream tildes_backend {
    server 127.0.0.1:80;
}

server {
    listen 80;
    server_name tildes.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name tildes.example.com;

    ssl_certificate /etc/ssl/certs/tildes.example.com.crt;
    ssl_certificate_key /etc/ssl/private/tildes.example.com.key;

    location / {
        proxy_pass http://tildes_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName tildes.example.com
    Redirect permanent / https://tildes.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName tildes.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/tildes.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/tildes.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:80/
    ProxyPassReverse / http://127.0.0.1:80/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend tildes_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/tildes.pem
    redirect scheme https if !{ ssl_fc }
    default_backend tildes_backend

backend tildes_backend
    balance roundrobin
    server tildes1 127.0.0.1:80 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R tildes:tildes /etc/tildes
sudo chmod 750 /etc/tildes

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status tildes

# View logs
sudo journalctl -u tildes -f

# Monitor resource usage
top -p $(pgrep tildes)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/tildes"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/tildes-backup-$DATE.tar.gz" /etc/tildes /var/lib/tildes

echo "Backup completed: $BACKUP_DIR/tildes-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop tildes

# Restore from backup
tar -xzf /backup/tildes/tildes-backup-*.tar.gz -C /

# Start service
sudo systemctl start tildes
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u tildes -n 100
sudo tail -f /var/log/tildes/tildes.log

# Check configuration
tildes --version

# Check permissions
ls -la /etc/tildes
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 80

# Test connectivity
telnet localhost 80

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep tildes)

# Check disk I/O
iotop -p $(pgrep tildes)

# Check connections
ss -an | grep 80
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  tildes:
    image: tildes:latest
    ports:
      - "80:80"
    volumes:
      - ./config:/etc/tildes
      - ./data:/var/lib/tildes
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update tildes

# Debian/Ubuntu
sudo apt update && sudo apt upgrade tildes

# Arch Linux
sudo pacman -Syu tildes

# Alpine Linux
apk update && apk upgrade tildes

# openSUSE
sudo zypper update tildes

# FreeBSD
pkg update && pkg upgrade tildes

# Always backup before updates
tar -czf /backup/tildes-pre-update-$(date +%Y%m%d).tar.gz /etc/tildes

# Restart after updates
sudo systemctl restart tildes
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/tildes

# Clean old logs
find /var/log/tildes -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/tildes
```

## Additional Resources

- Official Documentation: https://docs.tildes.org/
- GitHub Repository: https://github.com/tildes/tildes
- Community Forum: https://forum.tildes.org/
- Best Practices Guide: https://docs.tildes.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
