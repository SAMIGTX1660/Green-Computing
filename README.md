# Green Computing: Server Consolidation Laboratory

## Project Overview
This repository contains the architecture, container configurations, security rules, and workload benchmarks for a 4-service server consolidation experiment.

## Services Architecture
- **Web Server (Nginx):** 192.168.56.10:80 (Exposed via host port 8080)
- **Database Server (MariaDB):** 192.168.56.20:3306 (Isolated, no direct host port)
- **File Server (Samba):** 192.168.56.30:445
- **Monitoring Server (Ubuntu):** 192.168.56.40

## File Structure
- `docker-compose.yml`: Main container orchestration and resource limits (CPUs & Memory).
- `web-content/index.html`: Custom HTML rendered by the Nginx web server.
- `file-share/`: Shared volume directory for the Samba file service.
