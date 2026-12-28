# Changelog

All notable changes to this Chrony NTP role will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.2.4](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.2.3...v5.2.4) (2026-12-28)


### Dependencies

* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.2 in the minor-and-patch group ([#103](https://github.com/grzegorzfranus/ansible-role-chrony/issues/103)) ([c75c7e1](https://github.com/grzegorzfranus/ansible-role-chrony/commit/c75c7e111eb37cc5b5a910641d8fa1127a10e5bd))

## [5.2.3](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.2.2...v5.2.3) (2026-12-24)


### Bug Fixes

* **security:** protect system directories and refuse unusable source counts ([#100](https://github.com/grzegorzfranus/ansible-role-chrony/issues/100)) ([#101](https://github.com/grzegorzfranus/ansible-role-chrony/issues/101)) ([34b0ab6](https://github.com/grzegorzfranus/ansible-role-chrony/commit/34b0ab658214cb251df48d7f6fae9451001ca93d))

## [5.2.2](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.2.1...v5.2.2) (2026-12-24)


### Bug Fixes

* **validation:** check and document all variables and dictionary keys ([#97](https://github.com/grzegorzfranus/ansible-role-chrony/issues/97)) ([#98](https://github.com/grzegorzfranus/ansible-role-chrony/issues/98)) ([db69609](https://github.com/grzegorzfranus/ansible-role-chrony/commit/db6960967d4adca3a56041c885284352f96246fa))

## [5.2.1](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.2.0...v5.2.1) (2026-12-24)


### Bug Fixes

* **security:** let chronyd use custom directories under AppArmor and SELinux ([#94](https://github.com/grzegorzfranus/ansible-role-chrony/issues/94)) ([#95](https://github.com/grzegorzfranus/ansible-role-chrony/issues/95)) ([8f279d0](https://github.com/grzegorzfranus/ansible-role-chrony/commit/8f279d0379f31f592413d17a3d58ac740f69d2ba))

## [5.2.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.1.0...v5.2.0) (2026-12-24)


### Features

* **auth:** manage symmetric keys and NTS certificates ([#91](https://github.com/grzegorzfranus/ansible-role-chrony/issues/91)) ([#92](https://github.com/grzegorzfranus/ansible-role-chrony/issues/92)) ([96ca831](https://github.com/grzegorzfranus/ansible-role-chrony/commit/96ca83171423bee37472f84c32da7fd5865819dd))

## [5.1.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v5.0.0...v5.1.0) (2026-12-24)


### Features

* **sources:** add mixed sources, reference clocks and time server options ([#88](https://github.com/grzegorzfranus/ansible-role-chrony/issues/88)) ([#89](https://github.com/grzegorzfranus/ansible-role-chrony/issues/89)) ([6ac0c62](https://github.com/grzegorzfranus/ansible-role-chrony/commit/6ac0c622decbfb34c1ba950d7447452586ea86d5))

## [5.0.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v4.0.0...v5.0.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* **defaults:** follow the distribution defaults and remove options without effect ([#84](https://github.com/grzegorzfranus/ansible-role-chrony/issues/84)) (#86)

### Features

* **defaults:** follow the distribution defaults and remove options without effect ([#84](https://github.com/grzegorzfranus/ansible-role-chrony/issues/84)) ([#86](https://github.com/grzegorzfranus/ansible-role-chrony/issues/86)) ([90f6e35](https://github.com/grzegorzfranus/ansible-role-chrony/commit/90f6e354907146a007d2672583ba37365160bfa5))

## [4.0.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.5...v4.0.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* **platforms:** drop Ubuntu 22.04 and add EL 10 support ([#82](https://github.com/grzegorzfranus/ansible-role-chrony/issues/82)) (#83)

### Features

* **platforms:** drop Ubuntu 22.04 and add EL 10 support ([#82](https://github.com/grzegorzfranus/ansible-role-chrony/issues/82)) ([#83](https://github.com/grzegorzfranus/ansible-role-chrony/issues/83)) ([ba223a9](https://github.com/grzegorzfranus/ansible-role-chrony/commit/ba223a92f1169d3439d8d54ea5f99a2d5bd2de6a))

## [3.0.5](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.4...v3.0.5) (2026-12-23)


### Bug Fixes

* **role:** repair broken hosts and validate the configuration before restart ([#79](https://github.com/grzegorzfranus/ansible-role-chrony/issues/79)) ([#80](https://github.com/grzegorzfranus/ansible-role-chrony/issues/80)) ([90c8604](https://github.com/grzegorzfranus/ansible-role-chrony/commit/90c8604e072887b21f7e76370f88551ec908f2b1))

## [3.0.4](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.3...v3.0.4) (2026-12-21)


### Dependencies

* **deps:** bump raven-actions/actionlint from 2.2.0 to 2.3.0 in the minor-and-patch group ([#77](https://github.com/grzegorzfranus/ansible-role-chrony/issues/77)) ([89a543f](https://github.com/grzegorzfranus/ansible-role-chrony/commit/89a543f7a9fc640139f90ca658bb3caf22725ab4))

## [3.0.3](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.2...v3.0.3) (2026-10-19)


### CI/CD

* **release:** delete the release PR's CI run before the Merge Check Gate status ([#74](https://github.com/grzegorzfranus/ansible-role-chrony/issues/74)) ([#75](https://github.com/grzegorzfranus/ansible-role-chrony/issues/75)) ([db598d3](https://github.com/grzegorzfranus/ansible-role-chrony/commit/db598d3a25a69f99a5e9d948bf09d4f67bf19e5a))

## [3.0.2](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.1...v3.0.2) (2026-10-17)


### Documentation

* **readme:** describe the current CI and release pipelines ([#71](https://github.com/grzegorzfranus/ansible-role-chrony/issues/71)) ([#72](https://github.com/grzegorzfranus/ansible-role-chrony/issues/72)) ([fa1b0f8](https://github.com/grzegorzfranus/ansible-role-chrony/commit/fa1b0f825c23744f9b82c7fce72f67447677975c))

## [3.0.1](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v3.0.0...v3.0.1) (2026-10-17)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#65](https://github.com/grzegorzfranus/ansible-role-chrony/issues/65)) ([#66](https://github.com/grzegorzfranus/ansible-role-chrony/issues/66)) ([ef91daf](https://github.com/grzegorzfranus/ansible-role-chrony/commit/ef91daf67c605138bba29d3e34ed7e4bb2845ec7))

## [3.0.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.5.0...v3.0.0) (2026-10-17)


### ⚠ BREAKING CHANGES

* **platforms:** drop Debian 11 (Bullseye) support ([#67](https://github.com/grzegorzfranus/ansible-role-chrony/issues/67)) (#68)

### Features

* **platforms:** drop Debian 11 (Bullseye) support ([#67](https://github.com/grzegorzfranus/ansible-role-chrony/issues/67)) ([#68](https://github.com/grzegorzfranus/ansible-role-chrony/issues/68)) ([7547beb](https://github.com/grzegorzfranus/ansible-role-chrony/commit/7547bebd875eb0e2f38b37eeb6c92d9bcee30b74))

## [2.5.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.15...v2.5.0) (2026-08-18)


### Features

* **logrotate:** make dateformat configurable ([#63](https://github.com/grzegorzfranus/ansible-role-chrony/issues/63)) ([78b102d](https://github.com/grzegorzfranus/ansible-role-chrony/commit/78b102debf8d2224b9ee069428a860788003c1a1))

## [2.4.15](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.14...v2.4.15) (2026-08-13)


### Documentation

* update remaining reusable workflow version reference to [@main](https://github.com/main) ([#60](https://github.com/grzegorzfranus/ansible-role-chrony/issues/60)) ([1eb2bf5](https://github.com/grzegorzfranus/ansible-role-chrony/commit/1eb2bf532e0f3049a0dfc72fd115cc66eda01b6e))

## [2.4.14](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.13...v2.4.14) (2026-08-13)


### CI/CD

* track reusable workflows on main branch instead of pinned tag ([#57](https://github.com/grzegorzfranus/ansible-role-chrony/issues/57)) ([03d0331](https://github.com/grzegorzfranus/ansible-role-chrony/commit/03d03311e77514a9fed8c56f957493b1dd9e9125))

## [2.4.13](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.12...v2.4.13) (2026-08-10)


### Bug Fixes

* reapply configuration after upgrade and honour custom log paths ([#54](https://github.com/grzegorzfranus/ansible-role-chrony/issues/54)) ([71628ee](https://github.com/grzegorzfranus/ansible-role-chrony/commit/71628ee8456ab301128f6e82eedf69d9060ad8ac))

## [2.4.12](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.11...v2.4.12) (2026-08-10)


### Miscellaneous

* align lint and repository configuration ([#52](https://github.com/grzegorzfranus/ansible-role-chrony/issues/52)) ([bce5c20](https://github.com/grzegorzfranus/ansible-role-chrony/commit/bce5c20f056fc11ee76cbbb8891e80b30f44bc63))

## [2.4.11](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.10...v2.4.11) (2026-08-09)


### Documentation

* align comments and README with role standards ([#50](https://github.com/grzegorzfranus/ansible-role-chrony/issues/50)) ([bd9c4ed](https://github.com/grzegorzfranus/ansible-role-chrony/commit/bd9c4edac297dd79c0ba3a5eb5f07db9b59399d5))

## [2.4.10](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.9...v2.4.10) (2026-08-09)


### Bug Fixes

* correct tag inheritance and task idioms ([#48](https://github.com/grzegorzfranus/ansible-role-chrony/issues/48)) ([d21cf81](https://github.com/grzegorzfranus/ansible-role-chrony/commit/d21cf810dfec857b6d8947edb72d1403c6a425a9))

## [2.4.9](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.8...v2.4.9) (2026-07-29)


### Bug Fixes

* **chrony:** implement chrony remediation plan ([#46](https://github.com/grzegorzfranus/ansible-role-chrony/issues/46)) ([a62fc1b](https://github.com/grzegorzfranus/ansible-role-chrony/commit/a62fc1bf9ee18cf487be15feb57a2f7c274673cd))

## [2.4.8](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.7...v2.4.8) (2026-07-21)


### Documentation

* **tasks:** add execution flow comment to tasks main orchestrator ([#42](https://github.com/grzegorzfranus/ansible-role-chrony/issues/42)) ([386aa08](https://github.com/grzegorzfranus/ansible-role-chrony/commit/386aa08736ed84103d9056f258bee2b5a20cbb08))

## [2.4.7](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.6...v2.4.7) (2026-07-21)


### CI/CD

* **38:** align workflows with v3.0.1 blueprint and update documentation ([#39](https://github.com/grzegorzfranus/ansible-role-chrony/issues/39)) ([a350797](https://github.com/grzegorzfranus/ansible-role-chrony/commit/a350797642fa3719fef7c407ad4e188195c853c2))

## [2.4.6](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.5...v2.4.6) (2026-07-20)


### CI/CD

* **34:** upgrade github workflows to v3.0.1 and update documentation ([#36](https://github.com/grzegorzfranus/ansible-role-chrony/issues/36)) ([9863d36](https://github.com/grzegorzfranus/ansible-role-chrony/commit/9863d367c430af24aa044fb66326e9a2075f243c))

## [2.4.5](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.4...v2.4.5) (2026-06-29)


### Miscellaneous

* migrate workflows to github-workflows and align configuration ([#31](https://github.com/grzegorzfranus/ansible-role-chrony/issues/31)) ([28c1563](https://github.com/grzegorzfranus/ansible-role-chrony/commit/28c156345caa3db7c6ba612b35b879c18b43c071))

## [2.4.4](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.3...v2.4.4) (2026-06-02)


### Code Refactoring

* standardize comments, headers, and formatting ([#27](https://github.com/grzegorzfranus/ansible-role-chrony/issues/27)) ([b20d074](https://github.com/grzegorzfranus/ansible-role-chrony/commit/b20d0741931c54d6f3196701cfd6808fa721c0b1))

## [2.4.3](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.2...v2.4.3) (2026-06-01)


### Code Refactoring

* standardize comments ([#25](https://github.com/grzegorzfranus/ansible-role-chrony/issues/25)) ([d9d2e39](https://github.com/grzegorzfranus/ansible-role-chrony/commit/d9d2e39a42c7acc027ba39e64aae64ea869cb100))

## [2.4.2](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.1...v2.4.2) (2026-06-01)


### Documentation

* unify README structure and section ordering ([#23](https://github.com/grzegorzfranus/ansible-role-chrony/issues/23)) ([9612d8e](https://github.com/grzegorzfranus/ansible-role-chrony/commit/9612d8ef175c7b1540b1aa1ab75457eab37a4330))

## [2.4.1](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.4.0...v2.4.1) (2026-06-01)


### Documentation

* update OS support tables, document variables, and add assertions ([#21](https://github.com/grzegorzfranus/ansible-role-chrony/issues/21)) ([0e7a5cc](https://github.com/grzegorzfranus/ansible-role-chrony/commit/0e7a5cc95f1154ea30e6cedd8a007a3a21c3f1be))

## [2.4.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.3.0...v2.4.0) (2026-06-01)


### Features

* add support for Debian 13 (Trixie) and Ubuntu 26.04 (Resolute) ([#19](https://github.com/grzegorzfranus/ansible-role-chrony/issues/19)) ([8996330](https://github.com/grzegorzfranus/ansible-role-chrony/commit/8996330401dd328084a26df560615ad1c57d35c9))

## [2.3.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.2.0...v2.3.0) (2026-05-27)


### Features

* standardize chrony and logrotate configurations ([#16](https://github.com/grzegorzfranus/ansible-role-chrony/issues/16)) ([7979dbe](https://github.com/grzegorzfranus/ansible-role-chrony/commit/7979dbec43248bb5b864e67ae07b07cdb683f3d5))

## [2.2.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.1.3...v2.2.0) (2026-05-26)


### Features

* modernize and standardize chrony and logrotate templates ([#13](https://github.com/grzegorzfranus/ansible-role-chrony/issues/13)) ([49481eb](https://github.com/grzegorzfranus/ansible-role-chrony/commit/49481ebe2f339fd31c2a9a259970f8987e6e4734))

## [2.1.3](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.1.2...v2.1.3) (2026-05-24)


### Bug Fixes

* **ci:** fix sys.exit indentation in release workflow ([#11](https://github.com/grzegorzfranus/ansible-role-chrony/issues/11)) ([0ecafa0](https://github.com/grzegorzfranus/ansible-role-chrony/commit/0ecafa08b4fa1a81cf9ccd849cd8f64e238cd78a))

## [2.1.2](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.1.1...v2.1.2) (2026-05-24)


### Documentation

* add Role Output section to README.md ([#9](https://github.com/grzegorzfranus/ansible-role-chrony/issues/9)) ([daa920f](https://github.com/grzegorzfranus/ansible-role-chrony/commit/daa920f863dcb91e0416d63cc51c9fd695afbe3d))

## [2.1.1](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.1.0...v2.1.1) (2026-05-24)


### CI/CD

* standardize workflow pipeline and linter configs with shared guid… ([#7](https://github.com/grzegorzfranus/ansible-role-chrony/issues/7)) ([ddeda90](https://github.com/grzegorzfranus/ansible-role-chrony/commit/ddeda90c9e8ee8b261afa075540bbfe53f5918bf))

## [2.1.0](https://github.com/grzegorzfranus/ansible-role-chrony/compare/v2.0.1...v2.1.0) (2026-05-21)


### Features

* migrate to centralized CI, Release Please, and Galaxy publish ([#5](https://github.com/grzegorzfranus/ansible-role-chrony/issues/5)) ([9e57708](https://github.com/grzegorzfranus/ansible-role-chrony/commit/9e5770890287d906d8d92bb48ed0b70c071b5af0))

## [2.0.1] - 2026-05-18

### Fixed
- Upgraded `actions/checkout` from v4 to v6 (Node.js 24 compatible)
- Upgraded `actions/setup-python` from v5 to v6 (Node.js 24 compatible)

### Changed
- Standardized workflow and job naming to enterprise convention (Numbered Title Case)

## [2.0.0] - 2026-04-24

### ⚠️ BREAKING CHANGES

- **Variable rename: Internal variables now use `__chrony_` prefix** — All variables defined in `vars/` files
  (OS-specific constants like service names, config paths, package names) are now prefixed with double
  underscores to clearly distinguish them from user-configurable defaults per Red Hat CoP §3.1.4.
  See Migration Guide below.
- **Tag rename: All tags now use `chrony_` prefix** — Tags like `install`, `configure`, `setup` are now
  `chrony_install`, `chrony_configure`, `chrony_setup` per Red Hat CoP §3.1.4.
- **Removed `chrony_driftfile_path` and `chrony_keyfile_path` from `defaults/main.yml`** — These are
  OS-specific and are now only set in `vars/{os_family}.yml` as `__chrony_driftfile_path` /
  `__chrony_keyfile_path`.

### Added ✅

- **`meta/argument_specs.yml`** — Formal role argument specification per Red Hat CoP §3.1.20.
  Enables `ansible-doc -t role` documentation and automatic argument validation at role invocation.
- **Role Properties section in README** — Idempotent, atomic, check mode, roll-back, unit of automation,
  and outcome designations per Red Hat CoP §3.1.17.
- **Configuration backup** — Template tasks now use `backup: true` per Red Hat CoP §3.1.14.
- **Oracle Linux 9 platform support** in `meta/main.yml`.
- **Ubuntu 24.04 (Noble)** and **Debian 11 (Bullseye)** added to `meta/main.yml` platforms.
- **Molecule idempotency test** — Added `idempotence` step to test sequence.
- **ansible-lint added to CI pipeline** — Lint job now runs both yamllint and ansible-lint.

### Changed 🔄

- **ansible-lint profile raised to `production`** — Previously `min`.
  Removed skip rules `role-name` and `meta-no-info`.
- **`tasks/assert.yml` reduced from 401 to ~130 lines** — Simplified to cross-field validations only
  (makestep format, rtcautotrim/rtcfile dependency, numeric ranges).
  Simple type/defined/choice checks removed — now handled by `argument_specs.yml`.
- **Idempotent directory creation** — Removed unnecessary `stat` + conditional patterns in `configure.yml`
  and `logrotate.yml`. `ansible.builtin.file` with `state: directory` is inherently idempotent.
- **Handler preserves enabled state** — `restart chrony` handler now sets `enabled: {{ chrony_service_enabled }}`.
- **`upgrade.yml` uses `state: latest`** — Previously used `state: present` which never actually upgraded.
- **`logrotate.yml` template src path fixed** — Removed redundant `templates/` prefix.
- **Service enable/disable tasks** now include `become: true`.
- **`meta/main.yml` galaxy_tags** — Moved from platform level to top-level only.
- **Molecule verification** — Fixed permission assertions to match actual role behavior.
- **Molecule preparation** — Replaced shell tasks with proper Ansible modules.

### Fixed 🔧

- **README phantom variable** — Removed `chrony_service_state` from docs (never existed in role).
- **README invalid example** — Fixed `chrony_ntp_source_mode: "client"` → `"pool"`.
- **README Ubuntu codename** — Fixed 24.04 codename from "Focal" to "Noble".
- **`verify.yml` permission mismatch** — Config file check now matches actual role behavior (0644/root).
- **`prepare.yml` shell usage** — Replaced `ansible.builtin.shell` with proper Ansible modules.

### Migration Guide 📋

If upgrading from v1.x, the following changes are required:

#### Variable renames (`vars/` internal variables)

```yaml
# These are INTERNAL variables — most users do NOT need to reference them.
# If you have overrides in inventory, update to new names:
chrony_package_name          → __chrony_package_name
chrony_service_name          → __chrony_service_name
chrony_ntp_service_name      → __chrony_ntp_service_name
chrony_systemd_timesyncd_service_name → __chrony_timesyncd_service_name
chrony_config_path           → __chrony_config_path
chrony_log_directory_user    → __chrony_log_directory_user
chrony_driftfile_path        → __chrony_driftfile_path
chrony_keyfile_path          → __chrony_keyfile_path
chrony_logrotate_config_path → __chrony_logrotate_config_path
chrony_binary_path           → __chrony_binary_path
```

#### Tag renames

```yaml
# Old → New
setup       → chrony_setup
init        → chrony_init
validate    → chrony_validate
requirements → chrony_requirements
install     → chrony_install
configure   → chrony_configure
config      → chrony_config
logrotate   → chrony_logrotate
upgrade     → chrony_upgrade
test        → chrony_test
verify      → chrony_verify
```

#### Removed defaults

```yaml
# These variables are REMOVED from defaults/main.yml
# They are now set automatically per-OS in vars/{os_family}.yml:
chrony_driftfile_path   # → auto-set as __chrony_driftfile_path
chrony_keyfile_path     # → auto-set as __chrony_keyfile_path
```

## [1.0.7] - 2025-11-25

### Added ✅
- **New `chrony_rtc_settings` section** - Dedicated configuration group for Real-Time Clock settings
- **`rtcfile` support** - Added `rtcfile_enable` and `rtcfile_path` options for RTC drift tracking between reboots
- **`rtcdevice` option** - Added support for custom RTC device path specification
- **RTC validation** - Added assertion to warn/fail when `rtcautotrim` is enabled without `rtcfile` (per chrony documentation requirement)
- **Comprehensive RTC assertions** - Added validation for all new RTC settings

### Changed 🔄
- **BREAKING: Moved `rtcautotrim` from `chrony_hardware_settings` to `chrony_rtc_settings`** - This correctly groups RTC-related settings together
- **BREAKING: Moved `rtcsync` and `rtconutc` to `chrony_rtc_settings`** - Previously standalone variables, now part of the RTC settings group
- **Renamed `rtcautotrim` to `rtcautotrim_enable` + `rtcautotrim_interval`** - Separate enable flag from interval value for better control
- **Separated hardware timestamping from RTC settings** - `hwtimestamp` and `refclock` are now independent from RTC configuration
- **Changed default for `enable_hw_timestamp`** - Changed from `true` to `false` (hardware timestamping requires specific NIC support)
- **Reorganized template sections** - Added dedicated "Real-Time Clock (RTC) Configuration" section in chrony.conf

### Fixed 🔧
- **Fixed `rtcautotrim` being ineffective** - According to [chrony documentation](https://chrony-project.org/doc/3.4/chrony.conf.html), `rtcautotrim` is only effective with `rtcfile` directive. The role now properly requires `rtcfile_enable: true` for `rtcautotrim` to work
- **Fixed incorrect grouping** - `rtcautotrim` was incorrectly placed under hardware timestamp settings, which are unrelated to RTC trimming

### Removed ❌
- **Removed `chrony_rtcsync_enable`** - Replaced by `chrony_rtc_settings.rtcsync_enable`
- **Removed `chrony_rtconutc_enable`** - Replaced by `chrony_rtc_settings.rtconutc_enable`
- **Removed `chrony_hardware_settings.rtcautotrim`** - Replaced by `chrony_rtc_settings.rtcautotrim_enable` and `chrony_rtc_settings.rtcautotrim_interval`

### Migration Guide 📋
If upgrading from 1.0.6, update your variables:

```yaml
# OLD (1.0.6)
chrony_rtcsync_enable: true
chrony_rtconutc_enable: true
chrony_hardware_settings:
  rtcautotrim: 30

# NEW (1.0.7)
chrony_rtc_settings:
  rtcsync_enable: true
  rtconutc_enable: true
  rtcfile_enable: true        # Required for rtcautotrim to work!
  rtcfile_path: "/var/lib/chrony/rtc"
  rtcautotrim_enable: true
  rtcautotrim_interval: 30
```

## [1.0.6] - 2025-09-04

### Changed 🔄
- Normalized all task and handler names to `Chrony | action | description` (removed emojis)
- Updated tags in `tasks/main.yml` to use only allowed tags; replaced `prerequisites` with `requirements`

### Fixed 🔧
- Removed disallowed tags `check` and `never` to comply with role policy
- Verified handler wiring: `notify: restart chrony` matches handler `listen: restart chrony`

### Quality Improvements 📈
- Added a rationale comment near Chrony template deployment about lack of config validate command
- Confirmed lint passes with zero issues after changes

## [1.0.5] - 2025-08-06

### Fixed 🔧
- **Documentation Correction** - Fixed README.md to accurately reflect supported `chrony_ntp_source_mode` options
- **Variable Documentation** - Corrected documentation to show only 'pool' and 'server' modes are supported (not 'client')
- **Example Configurations** - Updated all configuration examples to use valid 'pool' mode instead of unsupported 'client' mode
- **Parameter Validation** - Documentation now matches actual assertion validation that only accepts 'pool' or 'server' modes
- **Ansible Linting Issues** - Fixed all 6 critical linting violations:
  - Replaced `systemctl` shell commands with `ansible.builtin.systemd` module in prerequisites.yml
  - Added FQCN `ansible.builtin.meta` instead of bare `meta` in test.yml
  - Added `changed_when: true` directive to command task in test.yml
  - Replaced `state: latest` with `state: present` in upgrade.yml for better idempotency
  - Fixed Jinja2 spacing issue in logrotate.yml template variable
- **Task Naming Consistency** - Added missing emojis to all task names for consistent visual organization

### Changed 🔄
- **README.md Examples** - All example configurations now use `chrony_ntp_source_mode: "pool"` instead of invalid 'client' mode
- **Variable Table** - Updated variable description to show correct options: 'pool', 'server' (removed invalid 'client' option)
- **Prerequisites Tasks** - Modernized service checking logic using systemd module instead of shell commands
- **Task Emojis** - Enhanced all task names with appropriate emojis following role standards:
  - 📦 for package installation
  - ⚙️ for configuration tasks
  - 🔍 for checking/verification tasks
  - 📁 for directory creation
  - 🛑 for service stopping
  - 🔄 for service restarts and upgrades

### Quality Improvements 📈
- **Linting Compliance** - Achieved perfect ansible-lint score with 0 failures, 0 warnings on 17 files
- **Production Profile** - Role now meets 'production' validation criteria in ansible-lint
- **YAML Standards** - Passed yamllint validation with no formatting issues
- **Module Modernization** - Updated to use modern ansible.builtin modules throughout
- **Idempotency Enhancement** - Improved task idempotency with proper change detection
- **Test Task Idempotency** - Fixed `chronyc makestep` task to only report changes when clock is actually stepped, not always marked as changed

## [1.0.4] - 2025-06-24

### Changed 🔄
- **Professional Workflow Naming** - Renamed `galaxy.yml` to `publish-to-galaxy.yml` for better clarity
- **CI Pipeline Rebranding** - Renamed `ci.yml` to `test-and-validation.yml` with professional naming
- **Enhanced CI/CD Presentation** - Added emoji indicators throughout all GitHub Actions workflows
- **Improved Job Organization** - Renamed workflow jobs for better semantic meaning and clarity
- **Step Name Clarity** - Enhanced step descriptions with more specific and professional language

### Fixed 🔧
- **CI Badge Reference** - Updated README.md CI status badge to point to renamed `test-and-validation.yml` workflow
- **Documentation Consistency** - Fixed broken badge link that was still referencing old `ci.yml` workflow file

### Workflow Improvements 🚀
- **Galaxy Publishing**: Changed to `📦 Publish to Ansible Galaxy` with descriptive emoji
- **Testing Pipeline**: Updated to `🧪 Test & Validation Pipeline` for professional appearance
- **Job Naming**: Consistent professional naming across all workflows
- **Step Emojis**: Added relevant emoji to all workflow steps:
  - 📥 Check out the codebase
  - 🐍 Set up Python 3
  - 📦 Install dependencies / Install Ansible dependencies
  - 🔍 Lint code
  - 🧪 Molecule test
  - 🚀 Upload role to Ansible Galaxy / Run molecule test

### Repository Organization 📁
- **Workflow Consolidation**: Two professionally named workflows for complete CI/CD pipeline
- **Consistency**: Aligned all workflow naming and emoji usage for cohesive presentation
- **Documentation**: Enhanced workflow readability and maintenance across the board
- **Badge Accuracy**: Ensured CI status badges reflect current workflow structure

### Handler System Improvements 🔄
- **Enhanced Handler Documentation** - Added comprehensive header with variables and handler triggers explanation
- **Handler Naming Convention** - Added 🔄 emoji to handler names for visual consistency
- **Handler Functionality** - Updated from `service` to `systemd` module for better control
- **Service Management** - Added `enabled` parameter for proper service state management
- **Listen Directives** - Added proper `listen` directives for handler triggers
- **Task Integration** - Updated task notify statements to use simplified handler names

### Task System Enhancements 🎯
- **Main Tasks Organization** - Added emoji to all main task orchestration steps:
  - 📂 OS-specific variables gathering
  - 🧪 Variable validation and requirements checking
  - 🛠️ System prerequisites verification
  - 📦 Package installation
  - 🌐 Service configuration
  - 📝 Logrotate configuration
  - 🔄 Package upgrade
  - 🧪 Time synchronization verification
- **Task Flow Consistency** - Changed `import_tasks` to `include_tasks` for validation tasks
- **Handler Integration** - Fixed notify statements in configure.yml and upgrade.yml tasks

### Validation System Overhaul 🧪
- **Comprehensive Assert Updates** - Enhanced all 29 validation tasks with emoji and improved messaging
- **Emoji Integration** - Added 🧪 emoji to all assertion task names for visual consistency
- **Enhanced Error Messages** - Replaced verbose multi-line messages with clear, concise error descriptions using ❌ emoji
- **Success Feedback** - Added success messages with ✅ emoji showing actual variable values
- **Improved User Experience** - Removed `quiet: true` for better feedback during execution
- **Variable Context** - Enhanced error messages to include variable values using `| default('undefined')`
- **Validation Categories** - Improved all validation sections:
  - General Settings Assertions (4 tasks)
  - Logrotate Settings Assertions (1 task)
  - NTP Server Settings Assertions (7 tasks)
  - Package and Service Settings Assertions (3 tasks)
  - File Path and Permission Assertions (5 tasks)
  - Advanced Tuning Assertions (6 tasks)

### Task Verification and Debugging Enhancements 🔍
- **Verification Tasks** - Added emoji to all checking and verification tasks across all task files
- **Status Checking** - Enhanced tasks with 🔍 emoji for file/service status checks
- **Testing Framework** - Improved test.yml with comprehensive emoji usage:
  - 🔄 Handler flushing
  - 🚀 Force synchronization
  - 🧪 Time synchronization verification
  - 🔍 Status checking
  - ✅ Results display
- **Prerequisites Enhancement** - Added emoji to prerequisite service checks
- **Configuration Verification** - Enhanced configuration file and directory verification tasks

### Code Quality and Maintainability 📈
- **Professional Task Naming** - Consistent emoji usage across all task files following industry standards
- **Enhanced Readability** - Improved visual organization of tasks with meaningful emoji indicators
- **Debugging Support** - Better task identification during execution with emoji visual cues
- **Error Handling** - Comprehensive error messages with context and suggested solutions
- **Documentation Alignment** - All task names and descriptions follow consistent patterns

### Molecule Testing Framework Enhancements 🧪
- **Testing Infrastructure Updates** - Comprehensive emoji integration across all molecule test files
- **Enhanced Test Preparation** - Improved prepare.yml with Chrony service availability checks and better permission handling
- **Professional Test Execution** - Updated converge.yml with visual feedback for package cache updates and system initialization
- **Comprehensive Verification** - Enhanced verify.yml with detailed assertions and professional status reporting
- **Visual Test Feedback** - Added emoji indicators throughout all testing phases:
  - 🔄 Package cache updates and system operations
  - ⏳ System initialization waiting periods
  - 🛠️ Permission fixes and setup tasks
  - 🔍 Verification and checking operations
  - 📊 Debug and display results
  - 🧪 Assertions and testing validations
  - ✅ Success confirmations
  - ❌ Error reporting
  - 🎯 Final verification summaries

### Testing Quality Improvements 🔬
- **Molecule Test Coverage** - Enhanced test scenarios with better error handling and success reporting
- **Professional Test Output** - Improved readability and debugging capabilities during test execution
- **Test Documentation** - Enhanced test file headers with clear execution flow documentation
- **Verification Enhancements** - Added comprehensive assertions for binary existence, configuration validation, and time accuracy
- **Status Reporting** - Professional test result summaries with visual indicators and detailed feedback

### Documentation Enhancements 📚
- **README.md Comprehensive Overhaul** - Complete restructuring following professional documentation standards
- **Feature Showcase** - Added ✨ Features section with 10 key capabilities and emoji indicators
- **Architecture Documentation** - Added 🎯 Architecture section with topology diagrams and mode explanations
- **Quick Start Guide** - Added 🚀 Quick Start with step-by-step setup instructions for client/server configurations
- **Configuration Examples** - Added ⚙️ Configuration section with default and advanced setup examples
- **Verification Procedures** - Added 🔍 Verification section with comprehensive testing and validation commands
- **Security Documentation** - Added 🛡️ Security Features section with 6 key security capabilities and configuration examples
- **Troubleshooting Guide** - Added 🔧 Troubleshooting section with common issues and resolution steps
- **File Structure Documentation** - Added 📁 File Structure with complete directory tree and file descriptions
- **CI/CD Integration Details** - Added 🔧 CI/CD Integration section with workflow descriptions and features
- **Enhanced Testing Documentation** - Expanded 🧪 Testing section with comprehensive test matrix and local testing instructions
- **Professional Formatting** - Applied consistent emoji usage throughout all sections following repository standards

### Technical Improvements Summary 🔧
- **Files Modified**: Updated 12+ files with comprehensive emoji integration (8 task files + 3 molecule files + README.md)
- **Validation Enhanced**: 29 assertion tasks improved with better error handling and user feedback
- **Handler System**: Complete overhaul with proper systemd integration and listen directives  
- **CI/CD Pipeline**: Professional workflow naming and emoji integration across GitHub Actions
- **Testing Framework**: Molecule test files enhanced with emoji and professional feedback
- **Documentation Framework**: Complete README.md overhaul with professional structure and comprehensive guides
- **User Experience**: Enhanced visual feedback with meaningful emoji indicators throughout execution, testing, and documentation
- **Maintainability**: Improved code organization and debugging capabilities across all components
- **Standards Compliance**: Aligned with repository emoji and English-only policies across all documentation and code
- **Professional Presentation**: Consistent emoji usage and professional formatting throughout the entire role
- **Backward Compatibility**: All changes maintain full functionality while enhancing presentation
