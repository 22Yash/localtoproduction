# Technical accuracy notes

Check this file before writing lesson text. These are the facts most likely to be taught wrongly.

## Localhost, loopback and NAT
- `localhost` resolves to the loopback interface (`127.0.0.1` in IPv4, `::1` in IPv6). Packets sent to loopback stay entirely within the operating system kernel and never traverse physical network interfaces (Ethernet or Wi-Fi).
- A process listening explicitly on `127.0.0.1` or `localhost` rejects any external connection, even from devices on the exact same Wi-Fi network.
- Binding to `0.0.0.0` (all interfaces / `INADDR_ANY`) allows devices on the same local area network (LAN) to connect using the host's private LAN IP (e.g. `192.168.1.x:3000`), provided local OS firewalls (e.g. Windows Defender, macOS firewall) allow incoming traffic.
- Private IPv4 address blocks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) are non-routable over the public internet per RFC 1918.
- Home and office routers use Network Address Translation (NAT) to map many internal private IPs to a single public IP. Inbound requests from the public internet cannot reach an internal device without explicit port forwarding or an established outbound tunnel (e.g. ngrok, Cloudflare Tunnel).
- Developer laptops are not servers: consumer operating systems suspend execution on lid close or inactivity, Wi-Fi connections drop and change IPs dynamically, and consumer hardware lacks redundant power, cooling, or uptime guarantees.
- A single Node.js process on a single machine is a Single Point of Failure (SPOF): an uncaught exception, memory leak, or machine sleep drops all connected clients immediately.

## Event loop and blocking
- **Single-threaded JavaScript execution**: Node.js executes application JavaScript code on a single thread (the call stack). It does not execute JavaScript statements across multiple CPU cores simultaneously within a single process.
- **Non-blocking I/O**: Asynchronous operations (network sockets, database queries, file system calls via libuv thread pool) run in the background. While waiting for I/O to complete, the event loop continues cycling and processing other incoming events and requests. "One thread" does not mean "one thing at a time".
- **CPU blocking**: Synchronous compute-intensive code (e.g. giant JSON serialization/parsing, regex catastrophic backtracking, synchronous cryptography, complex sorting loops) hogs the call stack. While synchronous code executes, the event loop is completely frozen and cannot pick up new connections or fire ready callbacks, stalling all other users.
- **Solutions for heavy tasks**:
  - Offload CPU-bound computation to worker threads (`worker_threads`) or dedicated background worker services/queues (e.g. Redis + BullMQ).
  - Use streaming or chunked asynchronous APIs instead of giant synchronous operations.
  - Scale to multiple processes using Node's `cluster` module or process managers like PM2 to utilize multi-core CPUs.

## PaaS, IaaS and VPS
- **PaaS (Platform as a Service)** (e.g. Render, Vercel, Railway, Heroku):
  - Developer supplies code or a repository link.
  - The platform manages the build pipeline, OS patching, runtime environment, load balancing, automatic HTTPS certificates, reverse proxy routing, log aggregation, and vertical/horizontal scaling.
  - Trade-off: High developer velocity and minimal maintenance, but lower architectural control, potential vendor lock-in, and significantly higher cost at scale (CPU, RAM, bandwidth markups).
- **IaaS (Infrastructure as a Service)** (e.g. AWS EC2, Google Compute Engine, Azure VMs):
  - Provider provisions raw virtualized compute (VMs), VPC networking, block storage, and security groups.
  - The developer/organization manages the OS installation, kernel updates, security patching, runtime setup (Node, Python), process supervisors, web servers, and application deployments.
  - Trade-off: Maximum architectural flexibility and ecosystem integration, but requires dedicated DevOps skills and complex pricing/configuration.
- **VPS (Virtual Private Server)** (e.g. DigitalOcean, Hetzner, Linode/Akamai):
  - A sliced virtual machine running on shared host hardware with full `root` access.
  - Typically offers simple, predictable, fixed monthly billing (e.g. ~$4–$6/month for entry tiers TODO(verify)).
  - Trade-off: Cost-effective and straightforward for learning and small-to-medium production workloads, but requires the developer to manage Linux administration, security, backups, and failover manually.
- **Category overlap**:
  - The boundaries between VPS and IaaS are blurry and not strict; many modern VPS providers offer block storage, private networking, firewalls, and managed databases, while IaaS providers offer lightweight VPS-like tiers (e.g. AWS Lightsail TODO(verify)).
  - Production architectures commonly blend these paradigms: using PaaS for frontend/edge workloads and managed databases, with VPS or cloud VMs for backend compute.

## Why plain node dies
- **`SIGHUP` when the terminal closes**: Processes launched directly inside an interactive SSH shell belong to that shell session. When the SSH connection drops or the terminal closes, the kernel/shell sends `SIGHUP` (hangup signal), terminating foreground processes like `node server.js`. Using `&` or `nohup` detaches from hangup signals, but still does not restart a crashed process or start it after a reboot (`huponexit` / job-control signal behavior on Ubuntu LTS TODO(verify)).
- **Unhandled promise rejections**: In modern Node.js (default since Node 15 TODO(verify)), an unhandled promise rejection throws an uncaught error and terminates the process with a non-zero exit code (`ERR_UNHANDLED_REJECTION`), rather than silently staying alive in an inconsistent state.
- **Nothing starts at boot**: Running `node server.js` manually leaves no boot configuration. After `sudo reboot`, memory is cleared and `ss -ltn | grep 3000` returns nothing unless an init service (such as `systemd`) is registered to launch the app on startup.
- **What a process manager does**: A process manager daemonizes the app in the background, watches for non-zero exits and restarts it automatically (with backoff/max-restart limits), integrates with boot startup (e.g. `systemd`), and captures/rotates `stdout`/`stderr` logs.
- **Alternatives (`systemd` and Docker)**: `systemd` is Ubuntu's built-in OS-native service supervisor (`Restart=on-failure` / `Restart=always`). Docker containers also support restart policies (`--restart unless-stopped`). PM2 is a popular Node.js-specific process manager taught in this module (and uses `systemd` under the hood via `pm2 startup`).

## PM2 basics
- **Global install & permissions**: Install PM2 via `npm install -g pm2`. When Node.js is installed per-user with `nvm`, global installs do not need `sudo`; with system-wide Node installs, `sudo` or a configured user `npm` prefix is needed TODO(verify).
- **Daemon & logs**: `pm2 start server.js --name my-app` spawns the PM2 background daemon (`PM2_HOME`, default `~/.pm2`) and launches the app as its child in fork mode by default. Logs are written under `~/.pm2/logs`, and pressing `Ctrl+C` during `pm2 logs` only stops following the stream—it does not stop the app.
- **Crash recovery & restart loops**: PM2 watches child processes and restarts crashed apps automatically by default (incrementing the `restarts` counter). Repeated immediate crashes can trigger a restart loop; PM2 provides `restart_delay`, `exp_backoff_restart_delay`, `max_restarts`, and `min_uptime` to control backoff and limits TODO(verify).
- **Reboot persistence (`startup` + `save`)**: `pm2 startup` generates a `sudo env PATH=...` command that registers a `systemd` unit for the specified user (verify `nvm`'s Node `bin` path is included in `PATH` TODO(verify)). `pm2 save` writes `~/.pm2/dump.pm2` so PM2 resurrects those processes on boot. Re-run `pm2 save` whenever apps are added or removed, and always run `pm2 startup` for the non-root `deploy` user rather than `root`.
- **Everyday lifecycle**: `pm2 restart <name>`, `pm2 stop <name>` (keeps entry as `stopped`), `pm2 delete <name>` (removes entry from PM2), `pm2 logs`, and `pm2 save`.

## PM2 cluster mode
- **Node `cluster` module & PM2 as master**: When launched with `-i max` (or `-i <n>`), PM2's God Daemon acts as the cluster master using Node.js's built-in `cluster` module to fork multiple worker processes (`exec_mode: 'cluster'`).
- **Shared port**: All workers in a cluster share **one** TCP port (e.g. `3000`). The master owns the listening socket and hands incoming connections to workers; you cannot assign separate ports per worker in cluster mode.
- **Scheduling policy**: On Linux (and non-Windows platforms), Node's `cluster` module defaults to round-robin (`SCHED_RR`) connection distribution in the master process TODO(verify).
- **`pm2 scale`**: `pm2 scale <app> <count>` sets the exact worker count, while `+N` or `-N` scales relatively up or down within the host's CPU and RAM capacity.
- **Statelessness**: Workers are separate OS processes with separate V8 memory heaps. In-memory sessions, caches, rate-limit maps, or WebSocket rooms are not shared across workers—production apps need a shared store like Redis (or sticky sessions for WebSockets). Cluster mode only improves CPU concurrency when the server has multiple CPU cores.

## PM2 reload, limits and ecosystem file
- **`restart` vs `reload`**: `pm2 restart` stops all workers at once and starts them again, causing brief downtime. `pm2 reload` in **cluster mode** replaces workers one by one (starting a new worker before shutting down the old one) for zero-downtime deploys.
- **`reload` in fork mode**: In `fork` mode (a single process), `pm2 reload` has no second worker to absorb traffic and behaves like `pm2 restart` with brief downtime.
- **`SIGINT`, `kill_timeout`, and graceful shutdown**: On stop or reload, PM2 sends `SIGINT` first and waits up to `kill_timeout` (default typically `1600 ms` TODO(verify)) before sending `SIGKILL`. Handling `SIGINT` with `server.close(() => process.exit(0))` lets in-flight requests finish instead of dropping connections mid-response.
- **`max_memory_restart`**: `--max-memory-restart 300M` (or `max_memory_restart: '300M'`) restarts a worker if its RSS exceeds the cap. PM2 polls memory on a timer rather than continuously (check interval typically ~`30 s` TODO(verify)). This is a safety net against OOM crashes, not a fix for a memory leak.
- **Ecosystem file & `--update-env`**: `ecosystem.config.js` declaratively stores `name`, `script`, `instances`, `exec_mode`, `max_memory_restart`, `kill_timeout`, `env`, and `env_production` (selected via `--env production`). Pass `--update-env` to `pm2 reload` or `pm2 restart` whenever environment variables change so PM2 refreshes its cached process environment rather than reusing old values.

## PM2: cluster mode vs separate processes
- **Cluster mode** (`pm2 start server.js -i max`) runs several instances that **share one port**. Node's cluster module distributes connections. You cannot give each instance its own port in this mode.
- To get **separate ports** (5001, 5002, 5003), run separate processes in **fork mode** with different `PORT` environment variables. NGINX `upstream` then lists three servers.
- Teach lesson 3.3 as cluster mode. Teach the flagship lesson 4.3 as three separate processes, and say so explicitly so learners are not confused.
- Persist across reboots with `pm2 startup` then `pm2 save`.
- `pm2 reload` gives zero-downtime restarts in cluster mode. In fork mode it behaves like a restart.

## NGINX reverse proxy basics
- **Package file layout**: On Debian and Ubuntu NGINX packages, site server blocks live in `/etc/nginx/sites-available/<name>` and are activated by symlinking into `/etc/nginx/sites-enabled/` (removing `default` disables the welcome site) TODO(verify). Other distros and upstream NGINX packages use `/etc/nginx/conf.d/*.conf`.
- **`nginx -t` and `reload` vs `restart`**: Always run `sudo nginx -t` to validate syntax and includes before reloading. `sudo systemctl reload nginx` spawns new worker processes with the updated config and gracefully drains old workers without dropping active connections, whereas `restart` stops and starts the service, dropping in-flight connections.
- **`proxy_pass` trailing slash**: `proxy_pass http://127.0.0.1:3000;` (no URI path/trailing slash) forwards the full original request URI unchanged. Adding a trailing slash or path (e.g. `location /api/ { proxy_pass http://127.0.0.1:3000/; }`) rewrites the URI by replacing the matched `location` prefix TODO(verify).
- **Default `Host` header & `proxy_set_header Host`**: By default, NGINX sets the upstream `Host` header to `$proxy_host` (e.g. `127.0.0.1:3000`). Setting `proxy_set_header Host $host;` preserves the original client `Host` header (e.g. `example.com`).
- **Binding to `127.0.0.1`**: Binding Node.js explicitly to `127.0.0.1:3000` (loopback) ensures the backend cannot be reached directly from external network interfaces even if UFW rules are altered.
- **`502` vs `504`**: `502 Bad Gateway` means NGINX could not reach or get a valid response from the upstream (typically `connect() failed (111: Connection refused)` in `/var/log/nginx/error.log` when Node is down). `504 Gateway Timeout` means NGINX connected to the upstream, but the upstream took longer than `proxy_read_timeout` to respond.

## NGINX health checks and failover
- Open-source NGINX has **passive** health checks only: `max_fails` and `fail_timeout` on the `server` line in an `upstream` block. A server is marked unavailable after failures, then retried after `fail_timeout`.
- **Active** health checks (probing a health endpoint on a schedule) are **NGINX Plus**, which is commercial. Do not present them as available in the free version.
- Failover to the next server on error is controlled by `proxy_next_upstream`.
- "Health recovery" in the flagship lesson is therefore passive: after `fail_timeout`, NGINX tries the server again and, if it succeeds, it rejoins the pool.

## Load balancing algorithms
- Default is **round robin**. `least_conn` sends to the server with the fewest active connections. `ip_hash` pins a client IP to a server. Round robin can be weighted with `weight=`.
- Round robin is deterministic: request 1 goes to server 1, request 2 to server 2, and so on. Animations must reflect this.

## Redis caching
- Pattern taught is **cache-aside**: read cache, on miss read DB, then write to cache with a TTL.
- On POST/PUT/DELETE, **invalidate** (delete) the affected keys, or update them. Explain the stale-data risk if you do not.
- Cache stampede: many requests miss at once after a hot key expires. Mention mitigations (locking, jittered TTLs).
- Hit rate math: average read time = `hit_rate × cache_time + (1 − hit_rate) × db_time`. Example: `0.95 × 1 + 0.05 × 20 = 1.95`, shown as about 2 ms. Use the same rounding everywhere.

## SSH and first login
- **Host key prompt**: On the first connection to a remote server, the SSH client checks `~/.ssh/known_hosts`. Since no record exists yet, SSH prompts the user to verify the remote host's cryptographic public key fingerprint (typically Ed25519 or RSA). This verification prevents Man-in-the-Middle (MITM) attacks. Users should ideally compare this fingerprint with the console fingerprint shown in the VPS provider's dashboard before typing `yes`.
- **Port 22**: Default standard IANA network port for SSH (Secure Shell).
- **Default users**: Many VPS providers provision standard images with `root` and a temporary password or pre-installed SSH key, while others (like AWS EC2, GCP, or official cloud-init images) default to an unprivileged administrative user such as `ubuntu` or `debian` with passwordless `sudo` TODO(verify).
- **Encryption**: SSH encrypts all communications (credentials, interactive shell input, and output) over an encrypted channel using symmetric ciphers (e.g. ChaCha20-Poly1305, AES-GCM) negotiated during the initial key exchange.
- **Authentication logging**: On Ubuntu LTS systems, SSH login successes and failures are written to `/var/log/auth.log` (or accessed via `journalctl -u ssh` on recent systemd-journald setups TODO(verify)).
- **Automated bot scanning**: Public IPv4 addresses are relentlessly scanned by automated internet botnets on port 22 attempting dictionary attacks against `root`. Leaving password authentication enabled on public port 22 is an immediate security liability.
- **Key pair roles**: Asymmetric cryptography generates an Ed25519 or RSA key pair. The private key (`~/.ssh/id_ed25519`) must NEVER leave the client laptop and should be encrypted with a local passphrase. The public key (`~/.ssh/id_ed25519.pub`) is safe to share publicly and append to remote servers.
- **authorized_keys**: The remote server stores authorized public keys in `~/.ssh/authorized_keys`. File permissions must be strict (`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`); sshd will reject keys if the file or directory is group- or world-writable.
- **ssh-copy-id availability**: `ssh-copy-id` is a standard helper script on macOS and Linux that appends public keys with correct permissions. On Windows, `ssh-keygen` ships with OpenSSH in PowerShell, but `ssh-copy-id` is often omitted by default, requiring users to manually copy the public key string into `~/.ssh/authorized_keys` TODO(verify).
- **Testing before lockout**: Always keep an existing authenticated SSH terminal session open as a safety net, and open a second terminal window to verify key-based authentication works before turning off password login.
- **sshd_config and drop-in files**: The primary daemon configuration resides in `/etc/ssh/sshd_config`. On modern Ubuntu LTS releases, drop-in files in `/etc/ssh/sshd_config.d/` (such as `50-cloud-init.conf`) can re-enable `PasswordAuthentication yes` and override edits to the main file. Always verify the active effective configuration with `sudo sshd -T | grep -i passwordauthentication` TODO(verify).
- **Config testing**: Always run `sudo sshd -t` to validate configuration syntax before reloading the daemon. Invalid directives will fail the test, preventing a broken config from locking out future connections.
- **Service name on Ubuntu**: The SSH daemon systemd service on Ubuntu/Debian is named `ssh` (e.g. `sudo systemctl reload ssh`), whereas RHEL/CentOS systems name it `sshd` TODO(verify). Reloading the service updates configuration for new connections without terminating active sessions.

## Users, sudo and permissions
- **Least privilege and why not root**: The `root` account (UID 0) has unrestricted superuser authority over the entire Linux system. Running web applications as `root` violates least privilege: any remote code execution vulnerability, dependency compromise, or arbitrary file write in the app allows an attacker to take over the entire server. Furthermore, human typos executed as `root` can irrevocably delete operating system files or databases.
- **adduser vs useradd**: On Debian and Ubuntu systems, `adduser` is a high-level, interactive Perl wrapper around the low-level `useradd` utility. `adduser` creates the user's home directory (`/home/<username>`), copies default dotfiles from `/etc/skel`, sets up a primary group with matching name and UID/GID (typically starting at 1000 for interactive users), establishes correct permissions, and prompts to set an account password. In contrast, `useradd` requires explicit flags (`-m -s /bin/bash`) and leaves the account locked without a password unless separately configured.
- **The sudo group on Ubuntu**: Members of the `sudo` group are granted elevated administrative access defined in `/etc/sudoers` (`%sudo ALL=(ALL:ALL) ALL`). Commands run through `sudo` execute with `root` privileges while requiring the user's personal password (not the `root` password), preventing shared credentials. Furthermore, every command executed via `sudo` is logged to system journals (`/var/log/auth.log` or `journalctl`), providing an audit trail. On RHEL/CentOS systems, the administrative group is named `wheel` instead of `sudo` TODO(verify).
- **Secondary group assignment**: Adding a user to the `sudo` group requires the `-aG` flags with `usermod` (`usermod -aG sudo <username>`). The `-a` (append) flag is critical; omitting `-a` removes the user from all other supplementary groups. Group membership changes take effect on the user's next login session.
- **Authorized keys and permission bits**: SSH strictly enforces UNIX file permissions on `~/.ssh` and `~/.ssh/authorized_keys`. Directory permissions must be `700` (`drwx------` - read, write, execute for owner only) and file permissions must be `600` (`-rw-------` - read and write for owner only). If permissions permit group or other write access (e.g. `777`), the OpenSSH daemon's `StrictModes` check will silently ignore `authorized_keys` and reject key logins. Never attempt to "fix" permission errors by running `chmod 777`.
- **PermitRootLogin default**: In OpenSSH, the default value for `PermitRootLogin` on modern Ubuntu installations is `prohibit-password` (allowing public key logins for root, but disallowing password logins) TODO(verify). Explicitly setting `PermitRootLogin no` completely disables all interactive SSH access for `root`, forcing all logins to authenticate through an unprivileged user before elevating via `sudo`.
- **Keep-a-session-open rule**: Always maintain an established active SSH session while modifying user accounts, group memberships, permissions, or `/etc/ssh/sshd_config`. Test newly created credentials and SSH access from a second local terminal window before closing the administrative session. As in lesson 2.2, Ubuntu drop-in configs inside `/etc/ssh/sshd_config.d/*.conf` can override `/etc/ssh/sshd_config`, so always test syntax with `sudo sshd -t` and verify active settings with `sudo sshd -T | grep -i permitrootlogin` TODO(verify).

## UFW and deploying code
- **UFW defaults and rule order**: UFW (Uncomplicated Firewall) manages host packet filtering on Ubuntu (`iptables` / `nftables` backend TODO(verify)). Set default policies first (`sudo ufw default deny incoming` and `sudo ufw default allow outgoing`), add allow rules (starting with SSH) **before** running `sudo ufw enable`. UFW evaluates rules top-to-bottom (`sudo ufw status numbered`), and explicit allow/deny rules take precedence over default policies.
- **Policy and rule activation**: Default policy changes (`ufw default deny incoming`) and saved rules (`ufw allow OpenSSH`) are stored in UFW's configuration, but nothing is enforced until `sudo ufw enable` runs.
- **The `OpenSSH` profile name**: Ubuntu ships an application profile named `OpenSSH` (case-sensitive, defined in `/etc/ufw/applications.d/openssh-server`) covering port `22/tcp`. Inspect available profiles with `sudo ufw app list` and `sudo ufw app info OpenSSH` TODO(verify).
- **`DROP` vs `REJECT`**: UFW's default `deny` policy uses `DROP`, which silently discards unwanted packets without replying. External clients wait until their connection times out (`curl: (28) Connection timed out`). By contrast, `REJECT` (or an unfirewalled closed port) returns a TCP RST or ICMP error, producing an immediate `Connection refused`.
- **Docker bypassing UFW**: Publishing container ports with Docker (`-p 3000:3000`) inserts `iptables` NAT/FORWARD rules evaluated before UFW's standard `INPUT` rules, meaning Docker-published ports can become publicly reachable despite UFW blocking that port TODO(verify). Cloud providers also offer external provider-level firewalls / security groups in their dashboards.
- **Node.js installation options**: Avoid piping unread remote scripts directly into `bash`. Use either `nvm` (per-user under `deploy`) or NodeSource's official signed repository setup following their official documentation for the current Node.js LTS release TODO(verify). Note that `nvm` paths are loaded in interactive shells, so `systemd` or `PM2` startup services may require explicit binary paths TODO(verify).
- **`npm ci --omit=dev`**: `npm ci` performs a clean, deterministic install directly from `package-lock.json` without updating the lockfile. Adding `--omit=dev` excludes `devDependencies` (test runners, linters) on the production server.
- **Deploy keys**: For private Git repositories, generate a dedicated SSH key pair on the server as `deploy` and add its public key to the repo's **Deploy Keys** with **read-only** access, rather than placing a personal developer SSH key on the VPS.
- **`.env` permissions**: Never commit `.env` to Git (commit `.env.example` with placeholders only) and never reuse local development secrets in production. Generate strong secrets with `openssl rand -base64 32` and restrict file permissions with `chmod 600 .env` (`-rw-------`) owned by `deploy`.

## Linux and security
- Stop using `root` for deployment. Create a non-root user with `sudo`.
- Prefer SSH keys, then disable password login (`PasswordAuthentication no`). Warn to keep a second session open while changing SSH config.
- UFW: allow `OpenSSH` (22) **before** enabling the firewall, then allow 80 and 443. Enabling UFW without allowing SSH locks you out.

## TLS and DNS
- An **A record** maps a hostname to an IPv4 address. DNS changes can take time to propagate because of TTLs.
- HTTPS = TCP handshake first, then TLS handshake, then the HTTP request.
- Certbot with NGINX issues Let's Encrypt certificates, which are valid for a limited time. Renewal runs from a systemd timer or cron. Teach "auto-renewal" and how to test it with `certbot renew --dry-run`.

## Honesty about scale
- A single VPS with NGINX in front is still a **single point of failure**. State this plainly.
- Big companies usually use Docker and Kubernetes, managed load balancers, managed Redis and databases, CDNs, CI/CD, and monitoring. Module 7 covers this.

## Telemetry numbers
- Numbers such as `180 ms → 12 ms` are **illustrative simulation values**, not measured benchmarks.
