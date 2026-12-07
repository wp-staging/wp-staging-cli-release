# WP Staging CLI

**Run your production WordPress site locally — with one command.**

Turn any WP Staging backup into a fully working local copy of your live site: same content, same plugins, same database. **WP Staging CLI** sets up everything automatically on **Windows, macOS, or Linux** — no Docker expertise needed. Just copy, paste, run.

Site down? No problem. Extract and restore `.wpstg` backups **without a running WordPress installation** — ideal for disaster recovery or rescuing broken sites.

Built for developers and agencies who value their time.

> **License Required:**
> A valid [WP Staging Agency or Developer license](https://wp-staging.com) is required.

---

## Highlights

- **Dockerized Development Environments** — Spin up isolated WordPress environments with Docker Compose, including PHP-FPM, nginx or Apache, MariaDB, and Mailpit.
- **Cross-Site Communication** — Dockerized sites can send HTTPS requests to each other for features like WP Staging Remote Sync.
- **Offline Backup Restoration** — Restore WordPress sites and databases even when the original installation is broken or inaccessible.
- **Stream-Based Extraction** — Memory-efficient extraction of large `.wpstg` backup files using chunked processing.
- **Database Normalization** — Automatically process WP Staging placeholders (`{WPSTG_TMP_PREFIX}`, `{WPSTG_FINAL_PREFIX}`, etc.) for standard SQL import.
- **Backup Introspection** — Inspect backup headers, metadata, and file indexes without full extraction.
- **Cross-Platform Support** — Native binaries for Linux, Windows (10+), and macOS with platform-specific optimizations.
---

## Benchmarks

**Speed:** Extracted a 20 GB backup file in just 36 seconds on a modern computer with SSD storage.

---

## Installation

> **Heads-up for v1.10.0 and v1.11.0 users:** The built-in `wpstaging update`
> command is broken on these two releases and prints *"Update check skipped for
> development version"* instead of upgrading. As a one-time fix, reinstall with
> the official installer:
>
> ```bash
> curl -fsSL https://wp-staging.com/install.sh | bash
> ```
>
> From **v1.11.1** onwards `wpstaging update` works normally again.

### Quick Install (Recommended)

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://wp-staging.com/install.ps1 | iex
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd && del install.cmd
```

The installer will:
- Download the latest version for your platform
- Verify checksums for security
- Install to `~/.local/bin` (Linux/macOS) or `%LOCALAPPDATA%\Programs\wpstaging` (Windows)
- Add to your PATH automatically
- Install shell completion (Bash and Zsh on Linux/macOS)

### Install a Specific Version (including Beta/RC)

By default, the installer downloads the latest stable release. To install a specific version (including beta, alpha, or release candidate versions):

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash -s -- -v 1.4.3-beta.1
```

**Windows (PowerShell):**
```powershell
& ([scriptblock]::Create((irm https://wp-staging.com/install.ps1))) -v "1.4.3-beta.1"
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd -v 1.4.3-beta.1 && del install.cmd
```

**Available versions**: See all releases at [GitHub Releases](https://github.com/wp-staging/wp-staging-cli-release/tags)

### See the Installer Options

Run the installer with `--help` to print the options it accepts. Nothing is installed:

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash -s -- --help
```

**Windows (PowerShell):**
```powershell
& ([scriptblock]::Create((irm https://wp-staging.com/install.ps1))) -Help
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd --help && del install.cmd
```

An option the installer does not know stops the run with an error, so a typo such as
`--bindir` never installs to the wrong place.

### Install to a Custom Directory

Use the `--bin-dir` (`-d`) flag to install the binary to a specific directory instead of the auto-detected location:

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash -s -- --bin-dir /opt/tools
```

**Windows (PowerShell):**
```powershell
& ([scriptblock]::Create((irm https://wp-staging.com/install.ps1))) -d "C:\Tools"
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd --bin-dir C:\Tools && del install.cmd
```

The installer still sets up PATH, shell aliases, and completion scripts as usual.

### Extract Files Only (No Installation)

Use the `--extract` (`-e`) flag to download and extract all installable files to a directory without running the full installation. No PATH changes, shell aliases, or completion scripts are configured:

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash -s -- --extract /tmp/wpstaging-files
```

**Windows (PowerShell):**
```powershell
& ([scriptblock]::Create((irm https://wp-staging.com/install.ps1))) -e "C:\Temp\wpstaging-files"
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd --extract C:\Temp\wpstaging-files && del install.cmd
```

**Note:** `--bin-dir` and `--extract` cannot be used together.

### Pass Extra Arguments to Binary

Use the `--cli-args` (`-a`) flag to pass extra arguments to every wpstaging binary call the installer makes (version check and license registration):

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/install.sh | bash -s -- -a "--debug"
```

**Windows (PowerShell):**
```powershell
& ([scriptblock]::Create((irm https://wp-staging.com/install.ps1))) -a "--debug"
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/install.cmd -o install.cmd && install.cmd -a "--debug" && del install.cmd
```

**Note:** Only simple space-separated flags are supported. Arguments with embedded spaces are not supported.

### Manual Installation

If you prefer to download and install manually:

1. Download the latest release archive from:
   [GitHub Releases (main.zip)](https://github.com/wp-staging/wp-staging-cli-release/archive/refs/heads/main.zip)
2. Extract the archive and locate the binary in the `build` folder for your platform:
   - **Linux**: `build/linux_amd64/wpstaging` (64-bit) or `build/linux_i386/wpstaging` (32-bit)
   - **macOS**: `build/macos_arm64/wpstaging` (Apple Silicon) or `build/macos_amd64/wpstaging` (Intel)
   - **Windows (10+)**: `build/windows_amd64/wpstaging.exe` (64-bit) or `build/windows_i386/wpstaging.exe` (32-bit)
3. Make it accessible from anywhere on your computer:

**Linux / macOS:**
```bash
# User installation (no sudo required)
mkdir -p ~/.local/bin
mv wpstaging ~/.local/bin/
chmod +x ~/.local/bin/wpstaging

# Or system-wide installation
sudo mv wpstaging /usr/local/bin/
sudo chmod +x /usr/local/bin/wpstaging
```

**Windows:**
1. Create a directory: `C:\Program Files\wpstaging\`
2. Move `wpstaging.exe` to that directory
3. Add `C:\Program Files\wpstaging\` to your PATH environment variable

### Uninstallation

**Remove Docker Environment (Optional):**

If you've used the dockerize features, first remove all Docker containers and data:

```bash
wpstaging remove
```

This will stop and remove all Docker containers, volumes, and configurations.

#### Using the CLI (Recommended)

**Default uninstall** (deactivates license, removes binary, shell completions, and PATH entries):
```bash
wpstaging uninstall
```

**Full uninstall** (additionally removes cache, Docker sites, etc.):
```bash
wpstaging uninstall --full
```

#### Using the Uninstall Script

Alternatively, download and run the uninstall script directly:

**Linux / macOS / WSL:**
```bash
curl -fsSL https://wp-staging.com/uninstall.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://wp-staging.com/uninstall.ps1 | iex
```

**Windows (CMD):**
```cmd
curl -fsSL https://wp-staging.com/uninstall.cmd -o uninstall.cmd && uninstall.cmd && del uninstall.cmd
```

The full uninstaller will:
- Deactivate your license on the WP Staging server (if registered)
- Remove the wpstaging binary and aliases
- Remove PATH entries from shell configuration
- Remove cache and working directories

#### Manual Uninstallation

If you prefer to uninstall manually:

**Linux:**
```bash
# Deactivate license first
wpstaging deactivate --yes

# Remove binary
rm ~/.local/bin/wpstaging  # or: sudo rm /usr/local/bin/wpstaging

# Remove shell completions (if installed)
rm ~/.local/share/bash-completion/completions/wpstaging
rm ~/.local/share/zsh/completions/_wpstaging

# Remove license and cache data
rm -rf ~/.config/wpstaging
```

**macOS:**
```bash
# Deactivate license first
wpstaging deactivate --yes

# Remove binary
rm ~/.local/bin/wpstaging  # or: sudo rm /usr/local/bin/wpstaging

# Remove shell completions (if installed)
rm ~/.local/share/bash-completion/completions/wpstaging
rm ~/.local/share/zsh/completions/_wpstaging

# Remove license and cache data
rm -rf ~/Library/Application\ Support/wpstaging
```

**Windows (PowerShell):**
```powershell
# Deactivate license first
wpstaging deactivate --yes

# Remove binary
Remove-Item "$env:LOCALAPPDATA\Programs\wpstaging" -Recurse -Force

# Remove from PATH (manual step required)
# Go to System Properties > Environment Variables > User Variables > PATH
# Remove the wpstaging entry

# Remove license and cache data
Remove-Item "$env:APPDATA\wpstaging" -Recurse -Force
```

---

## Usage

```bash
wpstaging [command] [flags] <backupfile.wpstg>
```

- Commands must come first
- Flags and `<backupfile.wpstg>` can appear in any order

### Commands

Below are the available commands you can use. The tool is organized into groups to make it easy to work with backups, manage Docker environments, and handle WordPress sites.

**Site Commands:**

These commands help you manage multiple WordPress sites in your Docker environment.

| Command | Description |
|----------|-------------|
| `add` | Add a new WordPress site |
| `list` | List all sites or show details for specific sites |
| `del` | Delete one or more sites, or all sites |
| `enable` | Enable a WordPress site |
| `disable` | Disable a WordPress site |
| `reset` | Reset a WordPress site |
| `switch-php` | Switch PHP version for a site |
| `switch-wp` | Switch WordPress version for a site |

**Backup Commands:**

These commands help you work with WP Staging backup files to extract, restore, and inspect their contents.

| Command | Description |
|----------|-------------|
| `extract` | Extract files, database, or metadata from a WP STAGING backup |
| `restore` | Restore a WordPress site from a WP STAGING backup |
| `dump-header` | View backup header details |
| `dump-metadata` | View metadata from a backup file |
| `dump-index` | View backup index details |

**Docker Commands:**

These commands help you control Docker containers for your WordPress environment.

| Command | Description |
|----------|-------------|
| `start` | Start containers for a site or all sites |
| `stop` | Stop containers for a site or all sites |
| `restart` | Restart containers for a site or all sites |
| `status` | Display container status for a site or all sites |
| `shell` | Open an interactive shell in the PHP container |
| `remove` | Stop containers and remove all Docker data |
| `update-hosts-file` | Update the local hosts file with site entries |
| `generate-compose-file` | Generate docker-compose.yml (one site or all sites) |
| `generate-docker-file` | Generate Docker config files (one site or all sites) |

**SSL & Trust Commands:**

These commands manage the local SSL certificate authority and per-site leaf certificates that browsers use to trust your dockerized sites.

| Command | Description |
|----------|-------------|
| `reinstall-cert` | Re-issue the SSL certificate for one site, or for every site when no hostname is given. Pass `--reinstall-ca` to also rotate the certificate authority (alias for `reinstall-ca`). |
| `reinstall-ca` | Wipe the certificate authority, generate a fresh one, install it into the system trust store, and re-sign every site's certificate in one pass. |
| `verify-cert` | Audit the SSL certificate trust state across browser trust stores and per-site leaf certificates without modifying anything. |

**Other Commands:**

These commands help you manage your license, updates, and cache.

| Command | Description |
|----------|-------------|
| `register` | Activate your WP Staging Pro license |
| `update` | Update WP Staging CLI to the latest version |
| `clean` | Clean up cached data, license info, and temporary files |
| `help` | Help about any command |

**Hidden Commands** (shown with `--show-all`):

| Command | Description |
|----------|-------------|
| `deactivate` | Deactivate and remove the stored license key |
| `shell-db` | Open an interactive database shell for a site |
| `sweep-ca-trust` | Remove stale `WP Staging CLI` certificate authority entries from the system trust store |

### Your Backup File
`backupfile.wpstg` — The backup file you want to work with. You'll need this for `extract` and `restore` commands.

### Flags
See [WP Staging CLI Command Reference](./docs/COMMANDS.md) for a full list of available flags.

---

## Examples

### Extract a Backup

Extract all files and database from your backup to the default output directory.

```bash
wpstaging extract backupfile.wpstg
```

### Extract from Remote URL

Extract a backup directly from a remote URL without downloading it manually first.

```bash
# Using --from flag
wpstaging extract --from=https://example.com/backups/backup.wpstg

# Or pass URL directly as argument
wpstaging extract https://example.com/backups/backup.wpstg
```

The CLI will:
1. Validate the remote file (size and format)
2. Display backup information
3. Ask for confirmation before downloading
4. Download with progress indicator. An interrupted download resumes when the server supports partial downloads (HTTP Range requests). Otherwise it starts again from the beginning

The server must report the file size (`Content-Length` header).

For an `https://` URL, the CLI checks the server TLS certificate. If you trust a server that has a self-signed or expired certificate, add `--insecure-download` to skip this check.

### Extract and Prepare Database for Import

Extract your backup and automatically clean up the database file so it's ready to import with standard database tools.

```bash
wpstaging extract --normalizedb backupfile.wpstg
```

### Extract and Replace URL & Prefix

Extract your backup while replacing the site URL and database prefix. Perfect for moving your site to a new domain or environment.

```bash
wpstaging extract --normalizedb \
  --siteurl=https://example.local --db-prefix=wpsite backupfile.wpstg
```

---

### Restore to a Specific Directory

Restore your entire WordPress site (files and database) to a specific directory on your server.

```bash
wpstaging restore --path=/var/www/site backupfile.wpstg
```

Or, if you're already inside the WordPress root directory:
```bash
cd /var/www/site
wpstaging restore backupfile.wpstg
```

### Restore from Remote URL

Restore a WordPress site directly from a remote backup URL.

```bash
wpstaging restore --path=/var/www/site --from=https://example.com/backups/backup.wpstg
```

### Restore to External Database

Restore your site while connecting to an external or remote database server. Useful when your database is hosted separately.

```bash
wpstaging restore --path=/var/www/site \
  --db-name=dbname --db-user=user --db-pass=pass --db-host=host backupfile.wpstg
```

### Restore to Dockerized Site

Restore directly to an existing dockerized site using its hostname. Database credentials are auto-detected from the site's `.env` file.

```bash
wpstaging restore mysite.local backup.wpstg
wpstaging restore mysite.local --from=backup.wpstg
wpstaging restore mysite.local --from=https://example.com/backup.wpstg
```

The site must already exist (created with `wpstaging add mysite.local`).

---

### Dump Backup Index

See what's inside your backup file before extracting it. This shows you all the files included in the backup.

**Basic:**
```bash
wpstaging dump-index backupfile.wpstg
```

**Detailed output:**
```bash
wpstaging dump-index --data backupfile.wpstg
```

---

### Dockerize WordPress

Create isolated Docker-based WordPress environments for testing and development.

**Add a new site:**

Create a new WordPress site with a custom local domain.

```bash
wpstaging add https://mysite.local
```

**Add a new site and restore from backup:**

Create a new site and restore from a WP STAGING backup file in one step.

```bash
wpstaging add https://mysite.local --from=backup.wpstg
wpstaging add https://mysite.local --from=https://example.com/backup.wpstg
```

**New sites start in the sandbox:**

A new site starts in the sandbox, also one restored with `--from`. In the sandbox the site cannot reach the internet or your other local sites, and all mail goes to Mailpit. It is on before the site runs for the first time, so a copy of a live site cannot email real customers or call live services.

```bash
wpstaging add https://mysite.local                                      # Starts in the sandbox
wpstaging add https://mysite.local --from=backup.wpstg                  # Starts in the sandbox
wpstaging add https://mysite.local --sandbox=false                      # Keeps the internet on
wpstaging reconfigure mysite.local --sandbox=false                      # Turn the sandbox off
wpstaging reconfigure mysite.local --sandbox-allow-host=example.com     # Allow only example.com
```

**Run a site on Apache instead of nginx:**

Apache reads `.htaccess`, so rules from an Apache host work the same way on the local site. The CLI updates the WordPress block in `.htaccess`, and lines that Apache cannot use, such as `php_value`, become comments so the site does not show error 500.

```bash
wpstaging add https://mysite.local --use-apache
wpstaging reconfigure mysite.local --use-apache        # Move an existing site to Apache
wpstaging reconfigure mysite.local --use-apache=false  # Move it back to nginx
```

**Add a plain PHP site without WordPress:**

The site gets the same web server, PHP, database, and HTTPS setup. The database is empty and the site directory holds one placeholder `index.php`.

```bash
wpstaging add https://myapp.local --skip-wordpress
```

**Serve a site on extra hostnames:**

Each alias serves the same site directory. It works for every site type.

```bash
wpstaging add myapp.local --skip-wordpress --aliases=a.myapp.local,b.myapp.local
wpstaging reconfigure myapp.local --aliases=a.myapp.local   # Replace the list
wpstaging reconfigure myapp.local --aliases=                # Remove all aliases
```

**Add a multisite WordPress site:**

```bash
# Subdirectory mode (default)
wpstaging add mysite.local --multisite

# Subdomain mode
wpstaging add mysite.local --subdomains

# Subdomain mode with auto-created subsites
wpstaging add mysite.local --subdomains=blog.mysite.local,shop.mysite.local

# Subdomain mode with custom domain (WordPress 4.5+)
wpstaging add mysite.local --subdomains=blog.mysite.local,custom.local
```

When using `--from` with a multisite backup, both multisite and subdomain mode are auto-detected from the backup file. No flags needed.

**Sync subdomain hostnames after creating subsites in wp-admin:**

```bash
wpstaging update-subdomains mysite.local
```

This updates the web server config, SSL certificates, and `/etc/hosts` with all subsite hostnames from WordPress.

**Start containers:**

Start your Docker environment after adding sites or after stopping it.

```bash
wpstaging start
wpstaging start mysite.local  # Start a specific site only
```

**Manage WordPress sites:**

Add, list, reset, or remove WordPress sites in your Docker environment.

```bash
wpstaging add https://newsite.local
wpstaging list
wpstaging list site1.local site2.local  # Show details for multiple sites
wpstaging reset mysite.local  # Reset site to fresh WordPress
wpstaging reset mysite.local --wp=6.5  # Reset with specific WordPress version
wpstaging reset mysite.local --from=backup.wpstg  # Reset and restore from backup
wpstaging switch-php mysite.local 8.4             # Switch PHP version
wpstaging switch-wp mysite.local 6.5              # Switch WordPress version
wpstaging del oldsite.local
wpstaging del site1.local site2.local  # Delete multiple sites
wpstaging del  # Delete all sites (with confirmation)
```

**Access the staging site:**

Once running, visit your site in a browser.

```text
https://mysite.local
```

**Important Notes:**

- **Linux/macOS:** Some operations may ask for your password (sudo) to update your hosts file. This is normal and only happens during initial setup.
- **macOS Users:** On first site creation, a LaunchDaemon is installed that reads your site configurations and creates loopback IP aliases only for sites that exist. This requires one sudo prompt. After that, aliases survive reboots and no further sudo is needed for IP setup. The daemon is removed when you run `wpstaging remove`. For passwordless sudo setup, see [FAQ Q87](./docs/FAQ.md#q87). Alternatively, use `--skip-macos-auto-ip` to disable automatic IP binding.
- **External Service Conflicts:** If other services (Apache, nginx, MySQL) or other Docker containers are using ports on the wpstaging IP range, the CLI detects this and either auto-switches to the next available IP or port (for new sites) or shows clear error messages with diagnostic commands.
- **Skip hosts update:** If you prefer to manage your hosts file manually, use `--skip-update-hosts-file` when creating sites.

---

### Register Your License (Recommended)

Run the `register` command once to securely save your license:

```bash
# Interactive mode (prompts for license key)
wpstaging register

# Non-interactive mode (useful for scripts/automation)
wpstaging register -l=YOUR_LICENSE_KEY
wpstaging register --license=YOUR_LICENSE_KEY
```

Your license key is encrypted and validated. After registration, you can run any command without the `--license` flag.

**Alternative Methods for Automation:**

- **Environment variable** `WPSTGPRO_LICENSE`:
  - Unix/macOS: `export WPSTGPRO_LICENSE=YOUR_LICENSE_KEY`
  - Windows CMD: `set WPSTGPRO_LICENSE=YOUR_LICENSE_KEY`
  - Windows PowerShell: `$env:WPSTGPRO_LICENSE="YOUR_LICENSE_KEY"`

- **Per-command flag**: `--license=YOUR_LICENSE_KEY` (on extract/restore commands)

### Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `WPSTGPRO_LICENSE` | License key | `export WPSTGPRO_LICENSE=abc123...` |
| `WPSTGCLI_JSON_OUTPUT` | Enable structured JSON output | `export WPSTGCLI_JSON_OUTPUT=1` |
| `WPSTGCLI_JSON_PAGE` | Page number for paginated JSON output | `export WPSTGCLI_JSON_PAGE=2` |
| `WPSTGCLI_JSON_PAGE_SIZE` | Items per page for paginated JSON output | `export WPSTGCLI_JSON_PAGE_SIZE=50` |
| `WPSTGCLI_DEBUG` | Enable debug output | `export WPSTGCLI_DEBUG=1` |
| `WPSTGCLI_VERBOSE` | Show detailed per-file output | `export WPSTGCLI_VERBOSE=1` |
| `WPSTGCLI_QUIET` | Suppress informational output | `export WPSTGCLI_QUIET=1` |
| `WPSTGCLI_ALLOW_ROOT` | Allow running as root user | `export WPSTGCLI_ALLOW_ROOT=1` |

Boolean environment variables accept truthy values: `1`, `true`, `yes`, `on` (case-insensitive).

---

### Use a Config File

You can create a settings file to remember your preferences. This saves you from typing the same options repeatedly.

**Default path (OS-specific):**
- Linux/Unix: `~/.config/wpstaging/wpstaging.conf`
- macOS: `~/Library/Application Support/wpstaging/wpstaging.conf`
- Windows: `%APPDATA%\wpstaging\wpstaging.conf`

**Example settings:**
```ini
--path /var/www/site
--output-dir /var/www/backups
```

---

## System Requirements

**Minimum Requirements:**
- **Extract/Restore:** Any modern system with 512 MB RAM and sufficient disk space (Windows 10+ / Server 2016+ for the binary; the CMD `install.cmd` one-liner needs Windows 10 1803+ / Server 2019+ for curl, the PowerShell `irm | iex` one-liner has no curl dependency)
- **Dockerize:** 2 CPU cores, 4 GB RAM, Docker 20.10.0+, Docker Compose 2.19.0+

**License:** WP Staging Pro (Agency or Developer plan required)

For detailed system requirements, see [System Requirements Documentation](./docs/SYSTEM-REQUIREMENTS.md).

---

## Release Notes

See [CHANGELOG.md](./CHANGELOG.md) for detailed release history and version changes.

---

## FAQ and Troubleshooting

For common issues and troubleshooting guidance, refer to [FAQ.md](./docs/FAQ.md).

---

## Automation and AI Agents

To drive a site from a script, an AI coding assistant, or any other program, see [AI Agent Usage](./docs/AI-AGENT-USAGE.md). It covers the JSON output format, exit codes, answering prompts without a person present, and the flags that avoid a password prompt altogether.

---

## Contributing

We'd love to hear from you!
Have a problem or idea? Let us know through our issue tracker.

- Submit an issue: https://github.com/wp-staging/wp-staging-cli-release/issues
- Check for existing issues before submitting new ones.
- Prebuilt binaries only — source contributions are not yet open.

---

## Acknowledgements

- [WP Staging Pro](https://wp-staging.com/) — The best backup and migration plugin for WordPress.
- [Go Programming Language](https://go.dev/) — The core language behind this tool.
- [Cobra](https://github.com/spf13/cobra) — CLI framework for Go applications.
- [bashunit](https://github.com/TypedDevs/bashunit) — Used for end-to-end testing.
