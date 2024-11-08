# Backup and Recovery Guide

## Overview

This guide covers how to backup your Addarr installation and restore it if needed. Regular backups are essential for maintaining your setup.

## What to Backup

### Essential Files
1. Configuration File
```bash
/path/to/config/config.yaml  # Main configuration
```

### Optional Files
1. Log Files
2. Custom Scripts
3. Cache Files

## Backup Methods

### Method 1: Manual Backup

#### Configuration Backup
```bash
# Stop Addarr (if running)
docker stop addarr  # For Docker
# or
systemctl stop addarr  # For systemd

# Backup configuration
cp /path/to/config/config.yaml /path/to/backup/config.yaml.bak
```

#### Full Backup Script
```bash
#!/bin/bash
# backup-addarr.sh

# Set variables
BACKUP_DIR="/path/to/backups"
DATE=$(date +%Y-%m-%d)
BACKUP_FILE="addarr-backup-$DATE.tar.gz"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create temporary directory
TMP_DIR=$(mktemp -d)

# Copy configuration
cp /path/to/config/config.yaml "$TMP_DIR/"

# Copy logs (optional)
cp /path/to/logs/* "$TMP_DIR/" 2>/dev/null

# Create archive
tar -czf "$BACKUP_DIR/$BACKUP_FILE" -C "$TMP_DIR" .

# Cleanup
rm -rf "$TMP_DIR"

echo "Backup created: $BACKUP_DIR/$BACKUP_FILE"
```

### Method 2: Docker Volume Backup

```bash
# Stop container
docker stop addarr

# Backup volume
docker run --rm \
  -v addarr_config:/source:ro \
  -v /path/to/backup:/backup \
  alpine tar -czf /backup/addarr-config-$(date +%Y-%m-%d).tar.gz -C /source .

# Restart container
docker start addarr
```

### Method 3: Automated Backups

#### Using Cron
```bash
# Add to crontab
# Backup every day at 3 AM
0 3 * * * /path/to/backup-addarr.sh
```

#### Using Docker Compose
```yaml
version: '3'
services:
  addarr:
    # ... other config ...
    labels:
      - "com.centurylinklabs.watchtower.enable=true"
  
  watchtower:
    image: containrrr/watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /path/to/backup:/backup
    command: --interval 86400 --cleanup --label-enable
    environment:
      - WATCHTOWER_BACKUP=true
      - WATCHTOWER_BACKUP_PATH=/backup
```

## Recovery Procedures

### Method 1: Configuration Recovery
```bash
# Stop Addarr
docker stop addarr  # For Docker
# or
systemctl stop addarr  # For systemd

# Restore configuration
cp /path/to/backup/config.yaml.bak /path/to/config/config.yaml

# Start Addarr
docker start addarr  # For Docker
# or
systemctl start addarr  # For systemd
```

### Method 2: Full Recovery from Backup

```bash
# Extract backup
tar -xzf /path/to/backup/addarr-backup-YYYY-MM-DD.tar.gz -C /path/to/config/

# Set correct permissions
chown -R 1000:1000 /path/to/config/  # Adjust UID/GID as needed
```

### Method 3: Docker Volume Recovery
```bash
# Remove existing volume
docker volume rm addarr_config

# Create new volume
docker volume create addarr_config

# Restore from backup
docker run --rm \
  -v addarr_config:/dest \
  -v /path/to/backup:/backup \
  alpine sh -c "cd /dest && tar -xzf /backup/addarr-config-YYYY-MM-DD.tar.gz"
```

## Best Practices

### Backup Strategy
1. Regular automated backups
2. Keep multiple backup copies
3. Store backups in different locations
4. Test recovery procedures

### Backup Retention
```bash
#!/bin/bash
# cleanup-backups.sh

# Keep last 7 daily backups
find /path/to/backups -name "addarr-backup-*.tar.gz" -mtime +7 -delete
```

### Security Considerations
1. Secure backup location
2. Encrypt sensitive data
3. Restrict backup access
4. Monitor backup status

## Verification

### Testing Backups
```bash
# Create test directory
mkdir -p /tmp/addarr-test

# Extract backup
tar -xzf /path/to/backup/addarr-backup-YYYY-MM-DD.tar.gz -C /tmp/addarr-test

# Verify files
diff /path/to/config/config.yaml /tmp/addarr-test/config.yaml
```

### Health Check
```bash
#!/bin/bash
# check-backup.sh

BACKUP_DIR="/path/to/backups"
LATEST_BACKUP=$(ls -t "$BACKUP_DIR"/addarr-backup-*.tar.gz | head -1)

if [ -z "$LATEST_BACKUP" ]; then
    echo "No backups found!"
    exit 1
fi

if [ $(find "$LATEST_BACKUP" -mtime +1) ]; then
    echo "Warning: Latest backup is older than 24 hours"
fi
```

## Emergency Recovery

### Quick Recovery Steps
1. Stop all services
2. Restore latest backup
3. Verify configuration
4. Start services
5. Test functionality

### Troubleshooting Recovery
- Check file permissions
- Verify configuration syntax
- Check log files
- Test connectivity 