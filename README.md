# Ansible Role: Chrony

| Source | Version | CI | License |
|---|---|---|---|
| [![Source Code](https://img.shields.io/badge/source-github-blue.svg)](https://github.com/grzegorzfranus/ansible-role-chrony) | [![Version](https://img.shields.io/github/v/release/grzegorzfranus/ansible-role-chrony)](https://github.com/grzegorzfranus/ansible-role-chrony/releases) | [![CI](https://github.com/grzegorzfranus/ansible-role-chrony/actions/workflows/ci.yml/badge.svg)](https://github.com/grzegorzfranus/ansible-role-chrony/actions/workflows/ci.yml) | [![License](https://img.shields.io/badge/license-apache2.0-brightgreen.svg)](LICENSE) |

This Ansible role installs and configures Chrony, a versatile implementation of the Network Time Protocol (NTP). It provides a robust, production-ready, and secure time synchronization solution with features like NTP server/pool configuration, log rotation management, service state control, and RTC alignment.

## ✨ Features

- ⏰ **Accurate Time Synchronization**: High-precision NTP client/server implementation
- 🔧 **Automatic Configuration**: Zero-configuration setup with sensible defaults
- 🛡️ **Security Hardening**: Secure file permissions and restrict binding/access control
- 🚀 **Service Management**: Complete systemd service configuration and management
- 📊 **Comprehensive Logging**: Detailed logging with rotation and archival
- 🧪 **Time Verification**: Built-in accuracy testing and validation
- 🌐 **Flexible Topology**: Support for both client, server, and hybrid configurations
- 🛰️ **Any Time Source**: NTP servers, pools and peers in one list, NTS, and reference clocks (PPS, PHC, SOCK, SHM)
- 🔄 **Automatic Updates**: Package upgrade capabilities with service management
- 📝 **Safe Configuration Deployment**: Every configuration is backed up, validated with `chronyd -p` and rolled back when invalid
- 🧪 **Container Testing**: Molecule scenarios (`default`, `logging`, `recovery`, `server`, `auth`) validated across 6 distributions in CI

## 🎯 Architecture

The role provides a flexible time synchronization architecture supporting both:

- **Client Mode**: Synchronizes time from external NTP servers/pools
- **Server Mode**: Acts as NTP server for local network clients
- **Hybrid Mode**: Can simultaneously serve and sync time

```text
External NTP Servers ←→ Chrony Server ←→ Local Clients
      (upstream)         (this host)      (downstream)
```

### Delivery Method Decision: Distribution Package Repositories

**Architecture Rationale**:
- **Systemd Integration**: Installing native OS packages (`chrony`) ensures seamless systemd unit integration, journald logging, and standard service supervision.
- **Distribution Security Updates**: Leveraging distribution package managers (`apt`, `dnf`) ensures access to security patches maintained by distribution vendors without manual recompilation.
- **Hardware Access**: Real-Time Clock (RTC) sync (`/dev/rtc`) and Hardware Timestamping / PPS (`/dev/pps0`) require direct host device access, which native binary deployments handle without complex container device pass-through.

## 📋 Requirements

- **Ansible**: 2.15 or higher
- **Python**: 3.9 or higher on target hosts
- **Network**: Internet access for NTP synchronization (client mode) or local connectivity
- **Privileges**: sudo/root access on target hosts

### Supported operating systems

List of officially supported operating systems for this role:

| OS Family | Version | Status |
|-----------|---------|---------|
| Ubuntu | 26.04 (Resolute) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Ubuntu | 24.04 (Noble) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian | 13 (Trixie)   | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian | 12 (Bookworm) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma, Oracle) | 10 | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma, Oracle) | 9 | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |

The role stops with an error on releases older than the ones listed here.

> **Note**: EL 8 is not supported — `python3-dnf` bindings are compiled for Python 3.6, which is incompatible with ansible-core >= 2.17. Use EL 9 or newer.

> **Note**: Debian 11 (Bullseye) is not supported since its LTS ended on 2026-08-31 — its packages are moving to archive.debian.org, so chrony can no longer be installed from the default sources. Use Debian 12 or newer.

> **Note**: Ubuntu 22.04 (Jammy) is not supported since version 4.0.0. Use Ubuntu 24.04 or newer, or stay on version 3.x of the role.

### Setup module

The role uses facts gathered by Ansible on the remote host. If you disable the Setup module in your playbook, the role will not work properly.

### Root access

This role requires root access for package installation and service management. Make sure you are using a user with root privileges.

## 🚀 Quick Start

### 1. Basic NTP Client Setup

```yaml
---
- name: Configure NTP Client
  hosts: all
  become: true
  roles:
    - role: grzegorzfranus.chrony
      vars:
        chrony_ntp_source_mode: "pool"
        chrony_service_enabled: true
```

### 2. Run the playbook

```bash
ansible-playbook -i inventory chrony-setup.yml
```

## ⚙️ Configuration

### Default Configuration

The role comes with production-ready defaults:

```yaml
# Time synchronization
chrony_ntp_source_mode: "server"
chrony_service_enabled: true

# Network sources
chrony_ntp_servers:
  - "0.pool.ntp.org iburst"
  - "1.pool.ntp.org iburst"

# RTC settings
chrony_rtc_settings:
  rtcsync_enable: true
chrony_maxdistance: 3.0
```

## ⬆️ Upgrading

### From 3.x to 4.0

Ubuntu 22.04 is not supported, and the role stops on releases older than the supported ones. Upgrade the host first or stay on 3.x.

### From 4.x to 5.0

Version 5.0 contains breaking changes. Check these points before you upgrade:

| Change | What to do |
|--------|------------|
| `chrony_command_key_id` is removed, it never had an effect | Remove it from your variables |
| `chrony_rtc_settings.rtcautotrim_interval` is now `rtcautotrim_threshold`, the value is a clock error in seconds | Rename the key, the role refuses the old name |
| `chrony_ntp_servers` has no `minpoll 4 maxpoll 8` by default | Nothing. Remove these options from your own list too when it contains public servers, because they limit the request rate |
| `initstepslew` is disabled by default | Nothing, `chrony_makestep` corrects the clock after the start |
| An empty `chrony_client_settings.conf_dir` is the new default and means the directory of the distribution. On EL it is `/etc/chrony.d` instead of `/etc/chrony/conf.d` | On EL move your files, or set `conf_dir: "/etc/chrony/conf.d"` |
| `chrony_leapsectz` accepts only `right/<timezone>` or an empty string | Replace `UTC` with `right/UTC` |
| Debian 13 and Ubuntu 26.04 use the leap second list of `tzdata`. The role no longer installs `tzdata-legacy` | Nothing. You can remove `tzdata-legacy` when nothing else needs it |
| `smoothtime` is set only on hosts that serve time | Nothing |
| `hourly` rotation really runs every hour and refuses a `dateformat` without the hour | Add `%H` to `dateformat` and check `count`, for example 720 files for 30 days |
| `ntpsec` and `openntpd` are stopped and disabled as well | Nothing |

## 📊 Variables

> [!IMPORTANT]
> Dictionary variables (`chrony_auth_settings`, `chrony_leapsec_settings`,
> `chrony_logrotate_options`, `chrony_rtc_settings`, `chrony_hardware_settings`,
> `chrony_system_settings`, `chrony_temp_compensation`, `chrony_client_settings`)
> are **replaced wholesale**, not merged. When overriding one, supply **all**
> of its keys — omitting a key causes validation to fail with
> `Invalid chrony_<name>`. The tables below list all keys.

### General Options

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_role_action` | Define which parts of the role to execute (Options: `all`, `prerequisites`, `install`, `configure`, `logrotate`, `upgrade`; note: `upgrade` upgrades the package and reapplies configuration) | `"all"` |
| `chrony_service_enabled` | Enable the chrony service on boot and keep it running (false stops and disables it) | `true` |
| `chrony_configure_logrotate` | Enable/disable logrotate configuration for Chrony logs (installs the `logrotate` package) | `false` |
| `chrony_port_disabled` | Disable NTP listening port (UDP 123) for client-only nodes | `false` |
| `chrony_bind_cmd_address_enable` | Restrict command socket binding to specific loopback addresses | `true` |
| `chrony_bind_cmd_addresses` | List of loopback addresses to bind the command interface to | `["127.0.0.1", "::1"]` |
| `chrony_bind_addresses` | Local addresses on which NTP requests are served (at most one IPv4 and one IPv6 address, empty means all) | `[]` |
| `chrony_port` | UDP port on which NTP requests are served (`chrony_port_disabled` takes precedence) | `123` |
| `chrony_cmdport` | UDP port of the command interface. `0` disables it, `chronyc` then works only for root on the host itself | `323` |
| `chrony_extra_config` | Additional `chrony.conf` content for directives without their own variable, one per line | `""` |
| `chrony_run_test` | Wait for time synchronization after configuration and fail when it is not reached (never steps the clock) | `false` |

### System Clock Management

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_ntp_source_mode` | Define how this host should operate (Options: `pool`, `server`) | `"server"` |
| `chrony_ntp_servers` | List of NTP servers to sync with (with options like iburst, minpoll, maxpoll) | `0.pool.ntp.org` to `3.pool.ntp.org`, each with `iburst` |
| `chrony_sources` | List of time sources of mixed types: `address` (required), `type` (`server`, `pool`, `peer`), `options`, `nts`, `key`. Replaces `chrony_ntp_source_mode` and `chrony_ntp_servers` when it is not empty | `[]` |
| `chrony_refclocks` | List of reference clocks: `driver` (`PPS`, `PHC`, `SOCK`, `SHM`), `parameter` (device, socket or segment), `options` | `[]` |
| `chrony_sourcedir_enable` | Read time sources from `chrony_sourcedir_path`. The role keeps its own sources there too (`ansible.sources`) and applies their changes with `chronyc reload sources` instead of a restart | `false` |
| `chrony_sourcedir_path` | Directory with `*.sources` files | `"/etc/chrony/sources.d"` |
| `chrony_maxdistance` | Maximum allowed root distance in seconds | `3.0` |
| `chrony_ntsdumpdir` | Directory for storing NTS cookies and keys | `"/var/lib/chrony"` |
| `chrony_num_minsources` | Minimum number of sources required for synchronization (1-10). The role refuses a number greater than the configured sources, a `pool` counts as 4 or as its `maxsources` | `1` |
| `chrony_maxupdateskew` | Maximum allowed skew for updates (in ppm) | `100.0` |
| `chrony_makestep` | Step clock if offset is larger than threshold (format: `"<threshold> <limit>"`, e.g. `'1.0 3'`, negative limit `'1.0 -1'` steps on every measurement) | `"1.0 3"` |
| `chrony_maxchange` | Largest accepted clock change (format: `"<offset> <start> <ignore>"`, e.g. `'1000 1 2'`), chronyd exits after more large changes than `<ignore>`. Empty disables the check | `""` |

> [!NOTE]
> With `chrony_sourcedir_enable: true` chronyd reads every `*.sources` file in the directory. On Ubuntu 26.04 the default
> directory contains the NTS servers of the chrony package, so the host uses them next to your own sources.
> Set another `chrony_sourcedir_path` when you do not want them.

### Security Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_default_access` | Default access policy (deny/allow) | `"deny"` |
| `chrony_local_stratum_enable` | Enable local reference source to serve time even when unsynchronized | `false` |
| `chrony_local_stratum` | Stratum level to report when serving time unsynchronized (1-15) | `10` |
| `chrony_local_stratum_orphan` | Let several servers with a local reference agree on one of them. Since chrony 4.7 the local reference becomes active only after 5 minutes without another source | `false` |
| `chrony_ratelimit` | Limit the response rate for NTP clients (`interval`, `burst`, `leak` and `kod`, each with a number, e.g. `"interval 1 burst 16"`). `kod` is not available on Debian 12. Empty disables the limit | `""` |
| `chrony_auth_settings` | Authentication settings dictionary (`enable`, `selectmode`: `require`, `prefer`, `mix`, `ignore`). `require` needs a source with `nts` or `key <id>` and `initstepslew` disabled | See the keys below |
| `chrony_keys` | List of symmetric keys: `id`, `value` (`HEX:<digits>` or ASCII without spaces), `type` (`MD5`, `SHA1`, `SHA256`, `SHA384`, `SHA512`, `AES128`, `AES256`, default `SHA256`). Replaces the whole key file, an empty list leaves an existing key file alone | `[]` |
| `chrony_nts_trusted_certs` | PEM files or directories with certification authorities trusted for NTS sources, in addition to the system ones | `[]` |
| `chrony_nts_system_certs` | Trust the certification authorities of the operating system for NTS sources | `true` |
| `chrony_nts_server_cert` | Path to the certificate that turns this host into an NTS server. Requires `chrony_nts_server_key` | `""` |
| `chrony_nts_server_key` | Path to the private key of this certificate. Requires `chrony_nts_server_cert` | `""` |
| `chrony_nts_processes` | Number of helper processes for NTS key establishment on an NTS server | `1` |
| `chrony_nts_ratelimit` | Limit the rate of NTS key establishment (`interval`, `burst`, `leak`, each with a number, e.g. `"interval 3 burst 1"`) | `""` |
| `chrony_ntp_clients` | List of access rules for NTP clients (format: `"allow <network>"` or `"deny <network>"`) | `[]` |

Keys of `chrony_auth_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `enable` | Set the source selection policy (`authselectmode`) | `false` |
| `selectmode` | `require`: only authenticated sources. `prefer`: unauthenticated sources only when no source uses authentication. `mix`: both kinds together. `ignore`: authentication does not matter for the selection | `"require"` |

### Leap Second Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_leapsectz` | Leap second aware timezone (`right/<timezone>`) used as the source of leap seconds. Debian 13+ and Ubuntu 26.04+ use the list `/usr/share/zoneinfo/leap-seconds.list` instead. An empty string disables the leap second source | `"right/UTC"` |
| `chrony_leapsec_settings` | Leap second handling configuration dictionary (`mode`, `maxslewrate`, `smoothtime`). `maxslewrate` always applies, `mode` needs a leap second source, `smoothtime` also needs a host that serves time | See the keys below |

Keys of `chrony_leapsec_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `mode` | How the clock is corrected for a leap second: `system` (by the kernel), `step`, `slew` (by chronyd) or `ignore` (like any other offset). Needs a leap second source | `"slew"` |
| `maxslewrate` | Maximum rate in ppm at which the clock is slewed. Always applies | `1000.0` |
| `smoothtime` | Smoothing of the time served to clients (`"<max-freq> <max-wander> [leaponly]"`). Needs a leap second source and a host that serves time | `"400 0.001 leaponly"` |

### Logging Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_log_enable` | Enable logging | `true` |
| `chrony_logdir_path` | Directory for storing log files | `"/var/log/chrony"` |
| `chrony_log_options` | What information to log (`rawmeasurements`, `measurements`, `selection`, `statistics`, `tracking`, `rtc`, `refclocks`, `tempcomp`) | `"measurements statistics tracking"` |
| `chrony_logchange` | Log clock changes larger than specified seconds | `"0.5"` |

### Logrotate Options

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_logrotate_options` | Dictionary of logrotate settings (`archive_directory_path`, `frequency`, `count`, `missingok`, `compress`, `nocreate`, `copytruncate`, `dateext`, `dateformat`) | See the keys below |

Keys of `chrony_logrotate_options`:

| Key | Description | Default |
|-----|-------------|---------|
| `archive_directory_path` | Directory for the rotated logs | `"/var/log/chrony/archive"` |
| `frequency` | `hourly`, `daily`, `weekly` or `monthly`. `hourly` needs `%H` in `dateformat` and switches `logrotate.timer` of the host to hourly runs with a systemd drop-in | `"daily"` |
| `count` | Number of rotated files to keep | `30` |
| `missingok` | Do not fail when a log file is missing | `true` |
| `compress` | Compress the rotated files | `true` |
| `nocreate` | Do not create an empty log file after the rotation | `true` |
| `copytruncate` | Copy and truncate the log file instead of moving it | `false` |
| `dateext` | Add a date to the names of the rotated files | `true` |
| `dateformat` | Format of this date | `".%Y-%m-%d"` |

### Real-Time Clock (RTC) Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_rtc_settings` | Dictionary of RTC settings (`rtcsync_enable`, `rtconutc_enable`, `rtcfile_enable`, `rtcfile_path`, `rtcautotrim_enable`, `rtcautotrim_threshold`, `rtcdevice`). `rtcfile_enable` requires `rtcsync_enable: false` | See the keys below |

Keys of `chrony_rtc_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `rtcsync_enable` | Let the kernel copy the system time to the RTC every 11 minutes | `true` |
| `rtconutc_enable` | Assume that the RTC keeps UTC | `true` |
| `rtcfile_enable` | Track the drift of the RTC in a file. Requires `rtcsync_enable: false` | `false` |
| `rtcfile_path` | Absolute path of this file | `"/var/lib/chrony/rtc"` |
| `rtcautotrim_enable` | Correct the RTC automatically. Requires `rtcfile_enable: true` | `false` |
| `rtcautotrim_threshold` | Error of the RTC in seconds that triggers the correction (1-86400) | `30` |
| `rtcdevice` | Absolute path of the RTC device. Empty uses the default of chronyd (`/dev/rtc`) | `""` |

### Hardware Timestamping & Reference Clock

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_hardware_settings` | Hardware timestamping and reference clock dictionary (`enable_hw_timestamp`, `hw_timestamp_interfaces` as one interface or a list, `refclock_enable`, `refclock_pps`, `refclock_precision`) | See the keys below |

Keys of `chrony_hardware_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `enable_hw_timestamp` | Enable hardware timestamping | `false` |
| `hw_timestamp_interfaces` | One interface or a list of interfaces, `*` means all | `"*"` |
| `refclock_enable` | Use a PPS device as a reference clock. `chrony_refclocks` offers more drivers and options | `false` |
| `refclock_pps` | Absolute path of the PPS device | `"/dev/pps0"` |
| `refclock_precision` | Precision of the PPS device in seconds | `"1e-7"` |

### System Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_system_settings` | System performance dictionary (`dumpdir`) | See the keys below |

Keys of `chrony_system_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `dumpdir` | Directory for the measurement history that chronyd saves when it stops | `"/var/lib/chrony"` |

### Temperature Compensation

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_temp_compensation` | Temperature compensation dictionary (`enable`, `sensor_file`, `update_interval`, `config_file`) | See the keys below |

Keys of `chrony_temp_compensation`:

| Key | Description | Default |
|-----|-------------|---------|
| `enable` | Correct the clock frequency by a measured temperature | `false` |
| `sensor_file` | Absolute path of the file with the temperature | `"/sys/class/thermal/thermal_zone0/temp"` |
| `update_interval` | Interval of the measurement in seconds | `30` |
| `config_file` | Absolute path of the file with the temperature and compensation points. The role does not create it | `"/etc/chrony/tempcomp"` |

### Client Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `chrony_client_settings` | NTP client options dictionary (`use_dhcp`, `dhcp_sourcedir`, `conf_dir`, `initstepslew`). An empty `conf_dir` uses `/etc/chrony/conf.d`, or `/etc/chrony.d` on EL. `initstepslew` is deprecated by chrony, use `chrony_makestep` | See the keys below |

Keys of `chrony_client_settings`:

| Key | Description | Default |
|-----|-------------|---------|
| `use_dhcp` | Use the time sources received from DHCP | `false` |
| `dhcp_sourcedir` | Directory with these sources | `"/run/chrony-dhcp"` |
| `conf_dir` | Directory with additional `*.conf` files. Empty uses `/etc/chrony/conf.d`, or `/etc/chrony.d` on EL | `""` |
| `initstepslew.enable` | Correct the clock at the start of chronyd. Deprecated by chrony, use `chrony_makestep` | `false` |
| `initstepslew.threshold` | Offset in seconds above which `initstepslew` steps the clock | `30` |

## 📌 Role Properties

| Property | Value | Description |
|----------|-------|-------------|
| **Idempotent** | ✅ Yes | Running the role multiple times with the same parameters produces the same result. |
| **Atomic** | ❌ No | The role can be partially applied. A failure mid-execution may leave the system in an intermediate state (e.g. package installed but not configured). |
| **Check Mode** | ✅ Supported | Works on configured and on clean hosts. On a host without chrony the configuration, service and logrotate tasks are skipped, because there is nothing to compare against yet. |
| **Diff Mode** | ✅ Supported | Template tasks support diff mode for change preview. |

## 📤 Role Output

This role does not set any public output facts. All internal facts use the double-underscore prefix (`__chrony_*`).

## 🔍 Verification

After deployment, verify time synchronization is working:

### Check Chrony Status

```bash
# Check service status
sudo systemctl status chrony

# View synchronization status
sudo chronyc tracking

# Check time sources
sudo chronyc sources -v
```

### Verify Time Accuracy

```bash
# Check current time sync status
sudo chronyc tracking | grep "Last offset"

# Wait for sync and verify
sudo chronyc waitsync 30
```

### Check Logs

```bash
# View Chrony logs (if logging enabled; one file per category in chrony_log_options)
sudo tail -f /var/log/chrony/tracking.log

# Check systemd logs
sudo journalctl -u chrony -f
```

## 🛡️ Security Features

- ✅ **Secure Default Configuration**: Minimal attack surface with deny-by-default access policy (`chrony_default_access: "deny"`)
- ✅ **File Permissions**: Configuration owned by `root` (`0644`), log directories owned by the service account (`_chrony` / `chrony`, `0750`)
- ✅ **Service Isolation**: Runs with minimal required system privileges under dedicated service account
- ✅ **Mandatory Access Control**: Custom paths work under the systemd sandboxing, AppArmor and SELinux, see [Custom Paths](#custom-paths)
- ✅ **Authentication**: Symmetric keys (`chrony_keys`, never shown in the output), NTS client and server, and a source selection policy (`chrony_auth_settings`)
- ✅ **Access Control**: Client subnet whitelist/blacklist capability (`chrony_ntp_clients`)
- ✅ **Command Interface Binding**: Binds command socket strictly to loopback addresses (`127.0.0.1`, `::1`) by default

### Custom Paths

The packages restrict chronyd to `/var/log/chrony`, `/var/lib/chrony` and its configuration directory. When you configure other paths, the role adds exactly these paths:

| Layer | Systems | What the role changes |
|-------|---------|-----------------------|
| systemd | all | `ReadWritePaths=` in the drop-in `50-chrony-paths.conf` |
| AppArmor | Debian, Ubuntu | A block in `/etc/apparmor.d/local/usr.sbin.chronyd`, also for custom `conf_dir`, `chrony_sourcedir_path`, NTS certificates, temperature sensors and SOCK reference clocks |
| SELinux | EL | File contexts `chronyd_var_log_t` and `chronyd_var_lib_t`, `etc_t` for a custom `conf_dir` and `chrony_sourcedir_path`, and `ntp_port_t` for a custom `chrony_port`. Installs `policycoreutils-python-utils` when it is needed |

- The service user becomes the owner of the configured write directories. Missing parent directories are created as `root` with the mode `0755`, existing ones are not changed.
- The role refuses system directories such as `/var/log` or `/srv`, everything below directories such as `/etc` or `/usr`, and paths with `//`, `.` or `..`.
- The systemd and AppArmor changes disappear when you return to the default paths. SELinux contexts and ports stay, remove them with `semanage fcontext -d` and `semanage port -d`.
- On EL keep NTS certificates below `/etc`, because the role sets no SELinux contexts for them.

### Uninstall

Automated removal is not currently in scope for this role. To remove Chrony manually, stop the service and remove the package using your distribution's package manager:

```bash
sudo systemctl disable --now chronyd   # 'chrony' on Debian/Ubuntu
sudo apt remove chrony                 # or: sudo dnf remove chrony
```

### Roll-back Capabilities

The role validates `chrony.conf` with `chronyd -p` before it restarts the service. When chronyd rejects the file, the role restores the previous one, fails with the message of chronyd and leaves the running service alone. A host whose configuration is already broken is repaired by running the role again.

Configuration files are backed up automatically using Ansible's `backup: true` directive. If you need to revert to a previous state:

1. Restore the configuration files from the `.bak` timestamps created in the configuration directory.
2. Restart the chrony service.

## 🧪 Check mode behavior

- All variable validation runs in Check Mode.
- On a host without chrony the role reports the package installation and skips the configuration, service and logrotate tasks.
- `chronyd -p` and the synchronization verification are skipped.

## 🌐 Network resilience

- Chrony uses NTP over UDP port 123. Ensure that firewalls are configured to allow outgoing UDP port 123 traffic to the specified NTP servers or pools.

## 🧰 Repository management

- This role relies on default OS package repositories to install chrony. It does not configure custom upstream repository sources directly.

## 🔧 Troubleshooting

### Service Issues

```bash
# Check configuration syntax ('/etc/chrony.conf' on EL)
sudo chronyd -p -f /etc/chrony/chrony.conf

# View detailed journald logs
sudo journalctl -u chrony --no-pager -n 50
```

### Sync Issues

```bash
# Force time synchronization immediately
sudo chronyc makestep

# Check firewall rules for UDP 123
sudo nmap -p 123 -sU 192.0.2.1
```

### Log Rotation Problems

```bash
# Check logrotate dry run
sudo logrotate -d /etc/logrotate.d/chrony
```

## 📁 File Structure

```
ansible-role-chrony/
├── .github/
│   ├── ISSUE_TEMPLATE/                # Issue templates for bug, feature, task
│   │   ├── bug_report.yml
│   │   ├── config.yml
│   │   ├── feature_request.yml
│   │   └── task.yml
│   ├── PULL_REQUEST_TEMPLATE/         # Pull request description template
│   │   └── pull_request_template.md
│   ├── workflows/
│   │   ├── ci.yml                     # CI pipeline
│   │   └── release.yml                # Release Please + Galaxy publish
│   ├── dependabot.yml                 # Dependabot configuration for GitHub Actions
│   └── zizmor.yml                     # zizmor policy: @main allowed for github-workflows only
├── defaults/
│   └── main.yml             # Default configuration variables
├── handlers/
│   └── main.yml             # Service restart and reload handlers
├── meta/
│   ├── main.yml             # Role metadata and Galaxy information
│   └── argument_specs.yml   # Native argument specification validation
├── molecule/                # Molecule testing framework
│   ├── auth/                # Symmetric keys and NTS with a server and two clients
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   ├── vars/
│   │   └── verify.yml
│   ├── default/             # Default testing scenario (NTP client/server)
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── logging/             # Log rotation & archival testing scenario
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── recovery/            # Broken host repair and invalid input scenario
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   ├── refuse.yml
│   │   ├── state.yml
│   │   └── verify.yml
│   └── server/              # Time server and client in two containers
│       ├── converge.yml
│       ├── molecule.yml
│       ├── prepare.yml
│       ├── state.yml
│       ├── vars/
│       └── verify.yml
├── tasks/
│   ├── main.yml             # Main task orchestration
│   ├── assert.yml           # Variable validation and system compatibility
│   ├── access.yml           # Access to custom paths (systemd, AppArmor)
│   ├── selinux.yml          # SELinux contexts and port for custom settings
│   ├── prerequisites.yml    # System preparation and conflict checking
│   ├── install.yml          # Package installation
│   ├── configure.yml        # Chrony configuration file and service
│   ├── logrotate.yml        # Logrotate setup
│   ├── upgrade.yml          # Package upgrade tasks
│   └── test.yml             # Validation and time check
├── templates/
│   ├── apparmor/
│   │   └── chronyd.j2       # AppArmor rules for custom paths
│   ├── chrony/
│   │   ├── ansible.sources.j2 # Time sources in the source directory
│   │   ├── chrony.conf.j2   # Main chrony configuration template
│   │   ├── chrony.keys.j2   # Symmetric keys
│   │   └── sources.j2       # Time sources, included by both files above
│   ├── logrotate/
│   │   └── chrony.j2        # Logrotate configuration template
│   └── systemd/
│       ├── logrotate-timer.conf.j2 # Hourly schedule drop-in for logrotate.timer
│       └── override.conf.j2 # Systemd ReadWritePaths drop-in template
└── vars/
    ├── main.yml             # Internal variables
    ├── debian.yml           # Debian family variables
    └── redhat.yml           # RedHat family variables
```

## 🏷️ Tags

All tags (except `always`) are prefixed with `chrony_` to avoid collisions. Use `--tags` to run selective parts of the role.

| Tag | Description |
|-----|-------------|
| `always` | Tasks that always run (variable loading and validation) |
| `chrony_setup` | Setup tasks including OS-specific variables, requirements, installation, configuration, and log rotation |
| `chrony_init` | Initial setup tasks |
| `chrony_validate` | Variable validation tasks |
| `chrony_requirements` | System requirements verification |
| `chrony_install` | Package installation tasks |
| `chrony_configure` | Configuration tasks of the service |
| `chrony_config` | Configuration tasks of the service and of the log rotation |
| `chrony_logrotate` | Log rotation configuration tasks |
| `chrony_upgrade` | Package upgrade tasks |
| `chrony_test` | Testing and verification tasks |
| `chrony_verify` | Verification tasks |

## CI/CD Pipeline

This repository uses centralized, reusable GitHub Actions workflows from [grzegorzfranus/github-workflows](https://github.com/grzegorzfranus/github-workflows) for quality assurance, security scanning, and release automation. They are referenced at `@main` on purpose, so the role always runs their latest version; `.github/zizmor.yml` allows `@main` for github-workflows only, and every other action stays pinned to a full commit SHA.

### CI Pipeline (`ci.yml`)

Runs on every pull request. A new push to the same pull request cancels the run in progress.

1. **Branch Name Lint** — enforces naming conventions (`feature/`, `bugfix/`, `fix/`, `hotfix/`, `release/`, `chore/`, `docs/`, `refactor/`, `test/`, `build/`, `ci/`, `perf/`, `revert/`)
2. **PR Title Lint** — enforces [Conventional Commits](https://www.conventionalcommits.org/) format (`feat:`, `fix:`, `ci:`, etc.)
3. **Workflow Lint** — yamllint, actionlint and zizmor on `.github/workflows` (`util-workflow-lint.yml`)
4. **Ansible CI** (`ansible-ci.yml`):
   - **Lint** — `yamllint` and `ansible-lint` (`ansible-lint.yml`)
   - **Galaxy Metadata Validation** — verifies `meta/main.yml` schema and requirements (`ansible-meta-validate.yml`)
   - **Security Scanning** — TruffleHog secret detection and Trivy IaC scanning (`ansible-security.yml`)
   - **Molecule Integration Tests** — run after lint, metadata and security pass: a playbook syntax check, then the `default`, `logging`, `recovery`, `server` and `auth` scenarios on Ubuntu 26.04, Ubuntu 24.04, Debian 13, Debian 12, Rocky Linux 10 and Rocky Linux 9 (30 jobs, `ansible-molecule.yml`)
   - **SBOM** — a CycloneDX SBOM generated by Trivy and uploaded as a workflow artifact (`ansible-sbom.yml`)
5. **Merge Check Gate** — single status check required by the repository ruleset; fails when any of the jobs above fails or is cancelled

### Release & Publish Pipeline (`release.yml`)

Automated via [Release Please](https://github.com/googleapis/release-please). Release runs on `main` never overlap; a new run waits for the previous one.

1. **Push to `main`** → Release Please creates or updates a Release PR with automated changelog generation
2. **Release PR Validation** → runs yamllint, actionlint and the Galaxy metadata check on the release branch, then sets the `Merge Check Gate` status on the Release PR: `success`, or `failure` with a link to the run. It also deletes the `CI` runs that GitHub holds for approval on the Release PR because Release Please opens it with `GITHUB_TOKEN`; unapproved, they would fail once the Release PR is merged
3. **Merge Release PR** → creates Git version tag and GitHub Release automatically
4. **Ansible Galaxy Publish** → publishes tagged release to Ansible Galaxy via `ansible-publish.yml` with exponential backoff retry logic

## Example Playbooks

### Basic NTP Server Setup

```yaml
---
- name: Configure Local NTP Server
  hosts: ntp_servers
  become: true
  roles:
    - role: grzegorzfranus.chrony
      vars:
        chrony_ntp_source_mode: "server"
        chrony_ntp_clients:
          - "allow 192.0.2.0/24"
```

### Advanced NTP Client with Hardware Timestamping

```yaml
---
- name: Advanced Chrony Configuration with Hardware Timestamping
  hosts: all
  become: true
  roles:
    - role: grzegorzfranus.chrony
      vars:
        chrony_ntp_source_mode: "pool"
        chrony_configure_logrotate: true
        chrony_log_enable: true
        chrony_hardware_settings:
          enable_hw_timestamp: true
          hw_timestamp_interfaces: "*"
          refclock_enable: false
          refclock_pps: "/dev/pps0"
          refclock_precision: "1e-7"
```

### Mixed Time Sources

```yaml
chrony_sources:
  - address: "time.cloudflare.com"
    options: "iburst"
    nts: true
  - address: "2.pool.ntp.org"
    type: "pool"
    options: "iburst maxsources 2"
  - address: "192.0.2.10"
    type: "peer"
```

### Time Server with a GPS Receiver

```yaml
chrony_ntp_servers: []
chrony_refclocks:
  - driver: "SHM"
    parameter: "0"
    options: "refid GPS precision 1e-1 offset 0.1 delay 0.2 noselect"
  - driver: "PPS"
    parameter: "/dev/pps0"
    options: "refid PPS lock GPS"
chrony_ntp_clients: ["allow 192.0.2.0/24"]
chrony_ratelimit: "interval 1 burst 16"
# Keep serving time when the receiver has no signal
chrony_local_stratum_enable: true
chrony_local_stratum: 10
```

### Symmetric Keys

Use the same key on the server and on its clients. Keep the value in Ansible Vault and generate it with `chronyc keygen 10 SHA256 256`.

```yaml
# On the server and on the clients
chrony_keys:
  - id: 10
    type: "SHA256"
    value: "{{ vault_chrony_key_10 }}"

# On the clients
chrony_sources:
  - address: "ntp1.example.com"
    options: "iburst"
    key: 10
chrony_auth_settings:
  enable: true
  selectmode: "require"
```

A changed key is applied with `chronyc rekey`, without a restart. Until the server and the client have the same key, the client does not accept the answers of this server.

### NTS Server with a Private Certification Authority

```yaml
# On the server
chrony_ntp_clients: ["allow 192.0.2.0/24"]
chrony_nts_server_cert: "/etc/chrony/ntp1.example.com.crt"
chrony_nts_server_key: "/etc/chrony/ntp1.example.com.key"

# On the clients
chrony_sources:
  - address: "ntp1.example.com"
    options: "iburst"
    nts: true
chrony_nts_trusted_certs: ["/etc/chrony/example-ca.crt"]
```

- The role does not create or copy certificates. The files must exist, otherwise the role stops before it changes the configuration.
- The service user (`_chrony` on Debian and Ubuntu, `chrony` on EL) must be able to read the private key. To have this user before the first run, run the role with `chrony_role_action: "install"` first.
- Restart chronyd after a renewal of the certificate.
- Clients connect to TCP port 4460 for the key establishment and to UDP port 123 for the time.

### Enhanced Security Configuration

```yaml
---
- name: Chrony Hardened Security Configuration
  hosts: ntp_servers
  become: true
  roles:
    - role: grzegorzfranus.chrony
      vars:
        chrony_default_access: "deny"
        chrony_ntp_clients:
          - "allow 192.0.2.0/24"
          - "deny 198.51.100.100"
        # NTS authenticates the time sources. With 'require' chronyd ignores every
        # source without authentication, so all sources below use NTS.
        chrony_ntp_servers:
          - "time.cloudflare.com iburst nts"
          - "nts.netnod.se iburst nts"
        chrony_auth_settings:
          enable: true
          selectmode: "require"
```

### Full Feature Production Setup

```yaml
---
- name: Configure Production Chrony NTP Service
  hosts: all
  become: true
  roles:
    - role: grzegorzfranus.chrony
      vars:
        chrony_service_enabled: true
        chrony_ntp_source_mode: "pool"
        chrony_ntp_servers:
          - "0.pool.ntp.org iburst"
          - "1.pool.ntp.org iburst"
        chrony_log_enable: true
        chrony_configure_logrotate: true
```

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!

### Commit Message Guidelines

This repository follows the [Conventional Commits](https://www.conventionalcommits.org/) specification (`type(scope): description`). Allowed commit types:

- `feat:` — A new feature
- `fix:` — A bug fix
- `refactor:` — Code change that neither fixes a bug nor adds a feature
- `docs:` — Documentation only changes
- `ci:` — Changes to CI configuration files and scripts
- `build:` — Changes that affect the build system or external dependencies
- `chore:` — Other changes that don't modify src or test files
- `test:` — Adding missing tests or correcting existing tests
- `perf:` — A code change that improves performance
- `revert:` — Reverts a previous commit
- `style:` — Changes that do not affect the meaning of the code (white-space, formatting, etc.)

### Branch Naming Conventions

Feature branches must conform to the repository CI branch name validation regex (`^(feature|bugfix|fix|hotfix|release|chore|docs|refactor|test|build|ci|perf|revert)/[a-zA-Z0-9-]+$`):

- `feature/<description>`
- `bugfix/<description>` or `fix/<description>`
- `docs/<description>`
- `chore/<description>`
- `refactor/<description>`

### Quality Gates

Before submitting a Pull Request, ensure your code passes all quality checks:

```bash
yamllint .
ansible-lint
molecule test --all
```

Centralized workflows from [github-workflows](https://github.com/grzegorzfranus/github-workflows) (branch `@main`) run these checks on every pull request, together with workflow lint (yamllint, actionlint, zizmor), security scans and the SBOM — see [CI/CD Pipeline](#cicd-pipeline).

## 📝 License

This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

## 👥 Author Information

This role was created by [Grzegorz Franus](https://github.com/grzegorzfranus).
