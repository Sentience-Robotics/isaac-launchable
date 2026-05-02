# Configuration Fixes for Custom VPS Deployment

## Summary
This document summarizes the fixes applied to make Isaac Launchable work on a custom VPS server.

## Issues Fixed

### 1. CDI Device Injection Error
**Problem:** Docker was failing with error: `failed to inject CDI devices runtime.nvidia.com/gpu=all`

**Root Cause:** 
- Docker 29.x with nvidia-container-runtime in "auto" mode was attempting to use CDI (Container Device Interface) which wasn't properly configured
- The `runtime: nvidia` syntax in docker-compose.yml was triggering CDI mode

**Solution:**
- Updated `docker-compose.yml` to use `deploy.resources.reservations.devices` syntax instead of `runtime: nvidia`
- Changed nvidia-container-runtime mode from "auto" to "legacy" in `/etc/nvidia-container-runtime/config.toml`
- Restarted Docker daemon to apply changes

**Files Modified:**
- `isaac-lab/docker-compose.yml` - Replaced `runtime: nvidia` with deploy syntax

### 2. Environment Configuration for Local/VPS Deployment
**Problem:** Configuration was set for Brev deployment (`ENV=brev`)

**Solution:**
- Changed `ENV=brev` to `ENV=localhost` in `docker-compose.yml` for local/VPS deployment

**Files Modified:**
- `isaac-lab/docker-compose.yml` - Updated web-viewer environment variable

### 3. Password Configuration
**Problem:** VSCODE_PASSWORD environment variable not set, causing containers to start with blank password

**Solution:**
- Created `.env` file in `isaac-lab/` directory for password management
- Docker Compose automatically reads `.env` file for environment variables

**Files Created:**
- `isaac-lab/.env` - Contains VSCODE_PASSWORD variable

## Configuration Changes

### docker-compose.yml Changes

**Before:**
```yaml
vscode:
  runtime: nvidia
  # ... other config
```

**After:**
```yaml
vscode:
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: all
            capabilities: [gpu]
  # ... other config
```

**Environment Variable:**
```yaml
# Before
- ENV=brev

# After
- ENV=localhost
```

## System Configuration

### nvidia-container-runtime Config
- Changed mode from `"auto"` to `"legacy"` in `/etc/nvidia-container-runtime/config.toml`
- This disables CDI mode and uses the legacy nvidia runtime

## Usage

1. Set password in `.env` file:
   ```bash
   cd isaac-lab
   echo "VSCODE_PASSWORD=your_password" > .env
   ```

2. Start containers:
   ```bash
   docker compose up -d
   ```

3. Access services:
   - Visual Studio Code: `http://localhost` (or VPS IP)
   - Isaac Sim viewer: `http://localhost/viewer`

## System Requirements Verified

- Docker 29.1.4
- Docker Compose v5.0.1
- NVIDIA Container Toolkit 1.18.1
- Ubuntu 22.04.5 LTS
- x86_64 architecture
- NVIDIA Quadro RTX 5000 GPU

## Notes

- The `.env` file should be added to `.gitignore` to avoid committing passwords
- Port 80 must be available for nginx service
- Firewall should allow ports: 80, 1024, 47998, 49100
