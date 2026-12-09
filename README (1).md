# Homelab: Network & Service Monitoring with Uptime Kuma on a Raspberry Pi

A self-hosted monitoring dashboard running in Docker on a Raspberry Pi. It watches public websites, the Pi itself, and the monitoring service, and sends alerts to Discord when something changes. This is the monitoring half of a help desk mini lab (the second half is the written [knowledge base](#knowledge-base)).

**Built:** December 9, 2026 (about 35 minutes from first container pull to working alerts)

## Skills demonstrated

- Deploying and managing a containerized service with Docker
- Configuring monitoring with different check types (HTTP, TCP port, ping)
- Setting up alert notifications (Discord)
- Reading uptime and response-time data and investigating a failed check
- Basic Linux command line and networking (finding the Pi's IP address, ports)
- Documenting a build with screenshots and a troubleshooting log
- Writing clear, repeatable help desk procedures (knowledge base articles)

## Architecture

```mermaid
flowchart LR
  PC[Windows PC<br/>web browser] -->|http://192.168.1.14:3001| K

  subgraph Pi[Raspberry Pi 192.168.1.14]
    K[Docker container<br/>uptime-kuma:2<br/>port 3001]
  end

  K -->|HTTPS every 60s| W[Cloudflare / GitHub /<br/>Google / YouTube]
  K -->|TCP port 3001| K
  K -->|Ping| Pi
  K -->|Alert| D[Discord channel]
```

## Hardware & software

| Item | Details |
|------|---------|
| Device | Raspberry Pi, **TODO: model and RAM** |
| OS | Raspberry Pi OS (desktop), **TODO: confirm version** |
| Container runtime | Docker, **TODO: version (`docker --version`)** |
| Monitoring app | Uptime Kuma (`louislam/uptime-kuma:2` image) |
| Alerts | Discord notification |
| Admin machine | Windows PC with a web browser on the same network |

## Setup steps

### 1. Install and start Uptime Kuma in Docker

Started the container from the official Docker image. Docker pulled the image because it wasn't on the Pi yet, then I confirmed the Pi's IP address with `hostname -I`.

```bash
docker run -d --restart=unless-stopped -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
hostname -I
```

The Pi's LAN address is `192.168.1.14` (the second address, `172.17.0.1`, is Docker's internal network).

![Docker pulling the Uptime Kuma image and checking the IP](docs/images/01-docker-run-and-ip.jpg)

### 2. Verify the container is healthy

`docker ps` shows the container up and `(healthy)`, with port 3001 published on all interfaces.

![docker ps showing uptime-kuma healthy on port 3001](docs/images/04-docker-ps-healthy.jpg)

### 3. First login

From the Windows PC I opened `http://192.168.1.14:3001`, created an admin account, and landed on an empty dashboard.

![Empty Uptime Kuma dashboard](docs/images/02-first-login-empty-dashboard.png)

### 4. Add monitors

Each monitor has a name, a target, and a check interval. The form defaults were a 60-second check interval, 0 retries, and a 48-second request timeout, and the monitors run every 60 seconds.

![Add New Monitor form](docs/images/03-add-monitor-form.png)

I created six monitors:

| Monitor | Type | Target | What it tells me |
|---------|------|--------|------------------|
| Cloudflare | HTTP(s) | https://www.cloudflare.com/ | Internet and DNS are working, site responds with 200 OK |
| GitHub | Website check | github.com | Same, for a second service |
| Google | Website check | google.com | Same |
| YouTube | Website check | youtube.com | Same |
| Uptime Kuma service | TCP port | 192.168.1.14:3001 | The monitoring app itself is accepting connections |
| Raspberry Pi host | Ping | 192.168.1.14 | The Pi is reachable on the network |

Using several kinds of check helps with troubleshooting. If the public sites fail but the Pi ping works, the problem is the internet connection. If the ping fails, the Pi itself is down.

![Cloudflare HTTP monitor showing Up, 200 OK](docs/images/05-cloudflare-monitor-up.png)

![TCP port monitor for the Uptime Kuma service](docs/images/06-tcp-monitor-uptime-kuma.png)

![Ping monitor for the Pi host](docs/images/09-ping-monitor-pi.png)

### 5. Set up Discord alerts

In Settings > Notifications I added a Discord notification and sent a test. The test message arrived in my Discord channel from the Kuma app.

![Notification settings with the Discord alert](docs/images/07-discord-notification-settings.png)

![Test message received in Discord](docs/images/08-discord-test-message.png)

Uptime Kuma notes that a notification has to be assigned to a monitor to work, so creating it is not enough on its own.

## What I built / What broke / How I fixed it

### What I built

A working monitoring dashboard for a small home network. Six checks run every minute, response times are graphed, and a Discord alert channel is connected. Everything runs from one Docker container on the Pi.

### What broke

**1. Typo in a command**
- **Problem:** I ran `sudo socker ps` and got `command not found`.
- **How I found it:** The error named the exact command I typed, which pointed straight at the spelling.
- **Fix:** Retyped it as `sudo docker ps`.
- **Lesson:** "Command not found" with an odd-looking name is usually a typo, so check spelling before assuming something isn't installed.

**2. Cloudflare monitor went DOWN: "Parse Error: Header overflow"**
- **What I saw:** After about 17 minutes of 100% uptime, the Cloudflare monitor turned red with the message `Parse Error: Header overflow`. Its 24-hour uptime dropped to 94.44%, and the current response showed N/A.
- **What the other monitors showed:** GitHub, Google, YouTube, and the Pi checks all stayed at 100% at the same time. That told me my internet connection and the Pi were fine, and the failure was specific to that one site's response.
- **How I found it:** **TODO: describe what you did (checked the next check, ran `curl -I https://www.cloudflare.com/` from the Pi, searched the error, etc.)**
- **Fix / outcome:** **TODO: did it recover on its own? Did you change anything? Write only what actually happened.**
- **Lesson:** Comparing several independent monitors quickly shows whether a problem is local or on one remote site.

![Cloudflare monitor showing DOWN with the parse error](docs/images/10-cloudflare-monitor-down.png)

### What I'd do differently

Name monitors carefully from the start (I had typos in a couple of names), and assign the Discord notification to every monitor right when I create it.

## Knowledge base

The second half of this lab is a help desk knowledge base: step-by-step articles written the way a technician would document fixes for users. Each one lists what it applies to, the steps, how to verify the fix, and when to escalate. See the full index in [`docs/kb/`](docs/kb/README.md).

1. [Reset a Forgotten Password](docs/kb/01-reset-a-forgotten-password.md)
2. [Fix a Printer That Won't Print](docs/kb/02-fix-a-printer-that-wont-print.md)
3. [Set Up a VPN Connection](docs/kb/03-set-up-a-vpn-connection.md)
4. [Troubleshoot "No Internet Connection"](docs/kb/04-no-internet-connection.md)
5. [Fix a Slow Computer](docs/kb/05-computer-running-slow.md)
6. [Set Up Multi-Factor Authentication](docs/kb/06-set-up-multi-factor-authentication.md)
7. [Unlock a Locked-Out Account (Active Directory)](docs/kb/07-unlock-a-locked-out-account.md)
8. [Fix Windows Update Stuck or Failing](docs/kb/08-windows-update-stuck-or-failing.md)
9. [Troubleshoot a Computer That Won't Turn On](docs/kb/09-computer-wont-turn-on.md)
10. [Handle a Suspicious (Phishing) Email](docs/kb/10-handling-a-suspicious-email.md)

## What I'd do next

- Practice the articles on real devices and add screenshots to each one.
- Add a public status page in Uptime Kuma.
- Add a Docker monitor and a keyword monitor for a more detailed check.
- Back up the `uptime-kuma` Docker volume.

## Resources

- Uptime Kuma install guide: https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install
- Pi walkthrough: https://pimylifeup.com/raspberry-pi-uptime-kuma
