# System Architecture — MediaVerse (Group 6)

This document describes the deployed cloud-native architecture of **MediaVerse**, a personal cloud media streaming service built on **Jellyfin**, **Docker**, **Nginx**, **IDCloudHost** (Compute VM + S3-compatible Object Storage), and **Cloudflare Free CDN**.

## Deployed Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["End Users & Test Clients (Public Internet)"]
        U1["Browsers (Desktop Chrome/Firefox, iPhone Safari, Android Chrome)<br/>Direct Play 720p H.264/AAC over HTTPS"]
        U2["Security & Load-Test Clients<br/>k6 v2.4.0, JMeter 5.6.3, curl / OpenSSL"]
    end

    subgraph Edge["Cloudflare Free Edge CDN & Authoritative DNS"]
        CF["https://mediaverse6.my.id<br/>Proxied A Record • SSL/TLS Full • Always Use HTTPS<br/>Static /web/ cached (HIT verified)"]
    end

    subgraph CloudVM["IDCloudHost VM: mediaverse-origin (SouthJKT-a / jkt01)<br/>Ubuntu 24.04 LTS • 2 vCPU • 2 GB RAM • 20 GB SSD • 2 GB Swap"]
        FW["Security Perimeter<br/>Cloud Firewall sg-mediaverse (TCP 22, 80, 443; Port 8096 blocked)<br/>UFW • Fail2ban • SSH Key-Only (Password & Root disabled)"]

        subgraph DockerNet["Docker Compose Bridge Network: mediaverse_net (172.28.0.0/24)"]
            NGX["mediaverse_proxy (nginx:1.27-alpine)<br/>IP: 172.28.0.10 • mem_limit: 128m<br/>Ports 80/443 • Let's Encrypt TLS 1.2/1.3 (SSL Labs A+)<br/>proxy_buffering off • Security & Cache-Control headers"]
            JF["mediaverse_core (jellyfin/jellyfin:10.10.7)<br/>IP: 172.28.0.20 • mem_limit: 1200m<br/>Internal Port 8096 only (not exposed publicly)<br/>PublishedServerUrl: https://mediaverse6.my.id<br/>Transcoding disabled (Direct Play only)"]
        end

        RCLONE["Rclone S3 FUSE Mount (systemd: rclone-s3-mount.service)<br/>Mount: /mnt/s3media (read-only, rslave bind to /media)<br/>VFS Cache Mode: full • Max Size: 3 GB • Min Free: 2 GB • Buffer: 8 MB"]
    end

    subgraph Storage["IDCloudHost S3 Object Storage (Source of Truth)"]
        S3["Private Bucket: mediaverse-storage-kelompok6<br/>Endpoint: https://is3.cloudhost.id<br/>7 Standardized 720p H.264/AAC MP4 Videos (288.9 MiB)"]
    end

    subgraph Pipeline["Offline Media Pipeline"]
        FF["Local FFmpeg Batch Transcode<br/>720p H.264 (CRF 23) + AAC 128k + faststart<br/>Uploaded via AWS CLI (aws s3 sync)"]
    end

    U1 -->|"HTTPS (443) https://mediaverse6.my.id"| CF
    U2 -->|"CDN Tests (HTTPS 443)"| CF
    U2 -->|"Direct Origin Baseline & TLS Audit<br/>https://mediaverse-origin.duckdns.org"| FW
    CF -->|"HTTPS (443) Origin Fetch on Cache MISS / Dynamic API"| FW
    FW --> NGX
    NGX -->|"HTTP (8096) internal"| JF
    JF -->|"Read-only bind mount (/media)"| RCLONE
    RCLONE -->|"S3 API over HTTPS (static access key, chmod 600)"| S3
    FF -->|"Direct S3 upload (bypasses VM)"| S3
```

## Key Architectural Decisions

### 1. Decoupled Storage with Origin-Mediated Streaming
- Media assets are stored permanently in **IDCloudHost Object Storage** (`mediaverse-storage-kelompok6`), completely decoupled from the VM's 20 GB local disk. The VM can be rebuilt without re-uploading any media.
- The bucket is mounted read-only at `/mnt/s3media` via `rclone mount` managed by systemd (`storage/systemd/rclone-s3-mount.service`), and bind-mounted into Jellyfin with `propagation: rslave` so the container recovers automatically if the mount restarts.
- The S3 bucket is kept **private** and is **not** connected directly to the CDN. On a CDN cache MISS, video bytes flow `S3 -> Rclone -> Jellyfin -> Nginx -> Cloudflare -> Client`, keeping Jellyfin authentication, playback tracking, and access policies in the request path.

### 2. Direct Play Pipeline (Zero Server-Side Transcoding)
- Because the VM has limited compute resources (2 vCPU, 2 GB RAM), all 7 sample videos are pre-encoded offline (`sample_media/transcode_samples.sh`) into universally compatible **720p H.264 / AAC MP4** with `-movflags +faststart`.
- Hardware/software transcoding, trickplay, chapter extraction, metadata downloaders, real-time monitoring, and scheduled scans are disabled in Jellyfin, keeping idle RAM usage at ~0.6–0.7 GiB and peak load-test RAM at 841 MiB.

### 3. Defense-in-Depth Security Perimeter
- **Network layer:** IDCloudHost Cloud Firewall (`sg-mediaverse`) permits only inbound TCP `22`, `80`, and `443`. Jellyfin port `8096` is never published to the host network.
- **Host layer:** UFW enabled (`deny incoming`, allow `22/80/443`), Fail2ban protecting `sshd`, SSH password login and root login disabled (ED25519 key-only access for team members).
- **Transport & HTTP layer:** Let's Encrypt TLS certificate auto-renewed via `certbot.timer` with deploy hook reloading Nginx. TLS 1.2 and TLS 1.3 only (**Qualys SSL Labs grade A+**). Security headers (`Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) enforced across `/`, `/web/`, and `/Videos/`.

## Adaptations from Initial Proposal

| Component | Initial Plan | Deployed System | Reason |
| --- | --- | --- | --- |
| Cloud Provider | AWS (EC2 + S3) | IDCloudHost (Jakarta) | AWS payment verification failed; Azure for Students rejected; IDCloudHost accepts local payment and retains >95% Linux/Docker/S3 parity |
| CDN | AWS CloudFront | Cloudflare Free | Free tier without 14-day trial limitation |
| Bucket Access | AWS IAM Role | Static S3 Access Key (`chmod 600`) | Native IAM Role not available on IDCloudHost VM |
| Streaming Mode | Adaptive Bitrate (HLS) | Direct Play 720p H.264/AAC | Live transcoding exceeds 2 GB RAM / 2 vCPU budget |
| VM Disk | 30 GB | 20 GB SSD + 2 GB Swap (3 GB Rclone cache) | Aligned with IDCloudHost Basic VM tier |
| Monitoring | AWS CloudWatch | IDCloudHost Metrics, `free -h`, `docker stats` | Provider-native tooling and shell telemetry |
| Repository | Private | Public with `main` branch protection | Branch protection rulesets require public repo on GitHub Free |
