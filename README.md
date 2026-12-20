# IT Infrastructure Homelab

A personal homelab running on my Dell XPS 13 using Windows, WSL2 and Docker.

I started this project to build on my experience in IT support and get more hands-on with Linux, networking, infrastructure management and automation. The aim was to build an environment where I could deploy services, understand how they communicate, monitor their availability and troubleshoot issues when things go wrong.

## Architecture

![Homelab architecture](diagrams/homelab-architecture.png)

## Environment

- **Host:** Dell XPS 13 7390
- **Operating system:** Windows 11
- **Linux environment:** WSL2
- **Container runtime:** Docker
- **Container management:** Docker CLI and Portainer
- **Private networking:** Tailscale

## Services

| Service | Function |
|---|---|
| Portainer | Docker container and stack management |
| Nginx | Local web server |
| Homepage | Central dashboard for lab services |
| Uptime Kuma | Service availability monitoring |
| AdGuard Home | DNS resolution and filtering |
| Tailscale | Private encrypted networking |
| Nextcloud | Self-hosted file storage |
| PostgreSQL | Nextcloud database |
| Redis | Nextcloud caching |
| n8n | Workflow automation and infrastructure checks |

## Lab Dashboard

Homepage acts as the main entry point for the lab, with services grouped by infrastructure, monitoring, networking, storage and automation.

![Homepage dashboard](screenshots/08-homepage.png)

## Docker Infrastructure

The lab currently consists of nine Docker containers. I use the Docker CLI to inspect container states and Portainer to manage containers, networks, volumes and application stacks.

![Portainer](screenshots/03-portainer-dashboard.png)

Checking container status from the Linux terminal:

```bash
sudo docker ps -a --format "table {{.Names}}\t{{.State}}\t{{.Status}}"
```

![Docker container status](screenshots/01-docker-container-status.png)

I also used `docker inspect` to check which containers had native Docker health checks configured.

```bash
sudo docker inspect \
  --format '{{.Name}} | {{if .State.Health}}{{.State.Health.Status}}{{else}}No healthcheck configured{{end}}' \
  $(sudo docker ps -aq)
```

![Docker health inspection](screenshots/02-docker-health-inspection.png)

One important distinction I encountered was that a container being marked as running does not necessarily mean the application inside it is healthy.

At the time of testing, all nine containers were running. Three had native Docker health checks configured and reported a healthy status. The remaining six had no native health checks configured, although some were monitored externally through Uptime Kuma.

## Monitoring and Automation

I use Uptime Kuma for service availability monitoring and n8n for processing infrastructure measurements and generating diagnostic reports.

### Uptime Kuma

Configured monitors for local services, DNS resolution and internet connectivity. This allows me to track availability, response times and service interruptions.

![Uptime Kuma](screenshots/09-uptime-kuma.png)

### n8n Infrastructure Checks

The workflow receives infrastructure measurements through a webhook, evaluates the results against defined conditions and produces a structured JSON report.

The workflow checks:

- Docker container states
- Native Docker health check status
- Health check coverage across containers
- Available Windows C: drive storage
- Available WSL memory

![n8n workflow](screenshots/06-n8n-workflow.png)

The report separates active infrastructure warnings from missing health checks and returns either `OK` or `CHECK` depending on whether any issues are detected.

### Testing Failure Detection

I wanted to verify that the workflow could actually detect a failure rather than just report normal operation.

I ran the check with all containers running, then deliberately stopped the Homepage container and ran it again.

| Check | Normal operation | Failure simulation |
|---|---|---|
| Running containers | 9/9 | 8/9 |
| Homepage | Running | Exited |
| Result | OK | CHECK |
| Warnings | None | Homepage exited |
| Containers reporting healthy | 3/9 | 2/9 |

**Normal operation**

![Normal operation](screenshots/04-monitoring-normal-operation.png)

**Simulated failure**

![Failure detected](screenshots/05-simulated-failure.png)

The workflow correctly identified the stopped container and included it in the warning output.

### Fixing False Positives

During initial testing, the workflow returned warnings for containers that were running normally but did not have a Docker health check configured.

The problem was that the monitoring logic treated a health status of `none` as a failure.

I updated the conditions to distinguish between:

- Running and healthy
- Running without a health check
- Stopped or exited
- Unhealthy

I also separated health check coverage from active warnings, so missing health checks remain visible without incorrectly reporting an incident.

The updated report includes the number of containers reporting a healthy status, the number without native health checks and the names of those containers.

This was a useful exercise in understanding the difference between container state, application health and monitoring coverage, as well as the importance of avoiding false-positive alerts.

### External Service Status

I added a separate workflow branch to query the GitHub Status API:

```text
https://www.githubstatus.com/api/v2/status.json
```

The response is processed into a report containing the service status, severity indicator, timestamp and suggested next troubleshooting step.

![GitHub API workflow](screenshots/07-github-api-monitor.png)

![GitHub API response](screenshots/07b-github-api-output.png)

The idea behind this was to explore how external service status checks could be used during service desk incident triage before investigating local devices or network issues.

## Networking

### AdGuard Home

Deployed AdGuard Home for DNS filtering and query monitoring.

During testing, it processed over 1,500 DNS queries and blocked 87 advertising-related requests.

![AdGuard Home](screenshots/10-adguard.png)

### Tailscale

Configured a private Tailscale network between my Linux environment and iPhone.

This gave me experience with encrypted private networking and an alternative to exposing services through public port forwarding.

![Tailscale](screenshots/11-tailscale.png)

## Self-Hosted Storage

Deployed Nextcloud with PostgreSQL and Redis as separate containers.

This introduced me to running an application with multiple dependent services, including a dedicated database and caching service, rather than deploying everything in a single container.

![Nextcloud](screenshots/12-nextcloud.png)

## Web Hosting

Deployed an Nginx container and verified that the web server was accessible locally on port 8080.

This is the starting point for further work with reverse proxies, HTTPS and application routing.

![Nginx](screenshots/13-nginx.png)

## What I Learned

- Deploying and managing containerised applications.
- Inspecting container states and health checks using the Linux CLI.
- Understanding application dependencies and multi-container deployments.
- Monitoring service availability and system resources.
- Understanding the difference between container state, application health and service availability.
- Working with DNS filtering and private networking.
- Using webhooks, HTTP requests and JSON in automation workflows.
- Testing monitoring logic through controlled failure simulations.
- Identifying and correcting false-positive alerts.
- Documenting infrastructure and troubleshooting processes.

## Next Steps

- [ ] Extend native Docker health checks to the remaining six containers.
- [ ] Schedule infrastructure monitoring workflows.
- [ ] Configure automated incident notifications.
- [ ] Implement and test backup and recovery procedures.
- [ ] Configure Nginx as a reverse proxy with HTTPS.
- [ ] Review container permissions and network segmentation.
- [ ] Implement centralised logging and metrics.
- [ ] Manage infrastructure configuration using Git.
- [ ] Explore infrastructure as code with Terraform.
- [ ] Deploy and monitor infrastructure in Microsoft Azure.
- [ ] Explore AI-assisted incident analysis.

## About

I'm a Computer Science graduate currently working in IT service desk support, with an interest in infrastructure, cloud engineering, networking and security.

This is an ongoing personal project that I use to experiment with technologies outside my day-to-day role and develop practical infrastructure skills.
