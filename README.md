# auto_patching

Ansible role that configures unattended OS patching on Debian-family and
RHEL-family Linux hosts. On Debian-family targets it installs and
configures `unattended-upgrades`; on RHEL-family targets it installs and
configures `dnf-automatic`. Both paths rely on the upstream systemd
timers that each distribution already ships — no custom cron, no third
party tooling.

By default the role installs **security updates only** at **03:00 local
time every day** and **does not reboot** the host. Reboot, email
notifications, schedule, splay, package exclusions, and update scope are
all configurable.

## Supported distributions

Family gating is on `ansible_os_family` (`Debian` or `RedHat`), so any
release in those families should work. The role is explicitly designed
and documented for:

- **Debian family**
  - Ubuntu 24.04 (noble), Ubuntu 26.04 (resolute)
  - Debian 12 (bookworm), Debian 13 (trixie)
  - Armbian (noble), Armbian (resolute)
  - Raspbian (bookworm)
- **RHEL family**
  - Rocky Linux 8 / 9 / 10
  - AlmaLinux 8 / 9 / 10
  - Oracle Linux 8 / 9 / 10

## Requirements

- Ansible 2.14 or newer on the controller.
- `root` (or `become: true`) on the managed host.
- Standard package repositories reachable from the host.

## Role variables

All variables are defined in `defaults/main.yml` and can be overridden
per host, group, or play.

| Variable | Default | Description |
| --- | --- | --- |
| `patch_update_scope` | `security` | `security` for security-only updates, `all` to also pull updates / bugfix origins. |
| `patch_auto_reboot` | `false` | Reboot the host automatically when an update requires it. |
| `patch_auto_reboot_time` | `"03:00"` | Local time (HH:MM) for the automatic reboot when enabled. |
| `patch_notify_email` | `""` | Destination address for patch reports. Empty disables email config entirely. |
| `patch_email_only_on_error` | `true` | When `true`, only email on failure / change requiring attention; when `false`, email on every run that did something. |
| `patch_blacklist_packages` | `[]` | Packages to never auto-upgrade (glob-style names). |
| `patch_remove_unused_dependencies` | `false` | Remove unused dependencies after a successful upgrade. |
| `patch_download_upgradeable_packages` | `false` | Debian family only. When `true`, sets `APT::Periodic::Download-Upgradeable-Packages "1"` so the daily timer pre-fetches packages before the install run. |
| `patch_remove_unused_kernels` | `true` | Debian family only. Maps to `Unattended-Upgrade::Remove-Unused-Kernel-Packages`. Set `false` to keep older kernels installed. |
| `patch_extra_allowed_origins` | `[]` | Debian family only. Extra entries appended to `Unattended-Upgrade::Allowed-Origins`. Same format as the built-in entries, e.g. `"origin=Docker"` or `"site=download.docker.com"`. |
| `patch_schedule_time` | `"03:00"` | Local time (HH:MM, 24h) when the patching run fires. |
| `patch_schedule_weekdays` | `""` | Optional systemd weekday filter. `""` = every day. Examples: `"Mon..Fri"`, `"Sun"`, `"Mon,Thu"`. |
| `patch_schedule_randomized_delay_sec` | `1800` | Splay (seconds) via systemd `RandomizedDelaySec`. The only splay knob — apt's `RandomSleep` and dnf-automatic's `random_sleep` are pinned to 0 so splay isn't double-applied. |
| `patch_schedule_oncalendar` | `""` | Escape hatch. If set, used verbatim as the timer `OnCalendar=` and the three variables above are ignored. Example: `"Sun *-*-* 02:30:00"`. |

## Scheduling

The role drops a systemd timer override into
`/etc/systemd/system/<timer>.d/auto-patching.conf` for every timer it
manages (`apt-daily.timer` + `apt-daily-upgrade.timer` on Debian,
`dnf-automatic.timer` on RHEL). The Debian timers share one schedule so
the apt cache is refreshed in the same window as the upgrade —
`apt-daily-upgrade.service` declares `After=apt-daily.service`, so the
cache refresh runs first when both fire together.

The default schedule is `*-*-* 03:00:00` with a 30-minute random delay.
For most cases, override `patch_schedule_time` and optionally
`patch_schedule_weekdays`. For arbitrary systemd calendar expressions,
use `patch_schedule_oncalendar` as an escape hatch:

```yaml
patch_schedule_oncalendar: "Sun *-*-* 02:30:00"
patch_schedule_randomized_delay_sec: 600
```

## Example playbook

```yaml
- hosts: linux_servers
  become: true
  roles:
    - role: auto_patching
      vars:
        patch_update_scope: security
        patch_auto_reboot: true
        patch_auto_reboot_time: "04:30"
        patch_notify_email: ops@example.com
        patch_blacklist_packages:
          - linux-image-*
          - docker-ce
```

## License

MIT

## Author

Filipe Utzig
