# ansible-system_toolkit

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_toolkit-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_toolkit)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_toolkit.svg)](https://github.com/lotusnoir/ansible-system_toolkit/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_toolkit?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_toolkit)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_toolkit)](https://galaxy.ansible.com/lotusnoir/system_toolkit)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

playbook to run ansibler modules separetly from any roles

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 4.5 s | 4.8 s | 1 |
| debian12 | 7.0 s | 5.4 s | 1 |
| debian13 | 4.5 s | 4.7 s | 1 |
| oraclelinux10 | 4.7 s | 1.8 s | 1 |
| oraclelinux8 | 1.5 s | 1.5 s | 1 |
| oraclelinux9 | 1.6 s | 1.9 s | 1 |
| redhat10 | 2.2 s | 2.1 s | 1 |
| redhat8 | 1.9 s | 1.9 s | 1 |
| redhat9 | 4.5 s | 4.6 s | 1 |
| rocky10 | 4.0 s | 2.0 s | 1 |
| rocky8 | 4.4 s | 4.0 s | 1 |
| rocky9 | 5.5 s | 5.9 s | 1 |
| ubuntu22 | 6.8 s | 5.8 s | 1 |
| ubuntu24 | 6.1 s | 3.2 s | 1 |
| ubuntu26 | 2.0 s | 1.8 s | 1 |
| **Mean** | **4.1 s** | **3.4 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Actions

| Variable | Default | Description |
|----------|---------|--------------|
| `toolkit_create_dirs` | `[]` | Directories to create: `path`, and optionally `mode`, `owner`, `group`. |
| `toolkit_clone_repos` | `[]` | Git repositories to clone: `repo`, `dest`, and optionally `version`, `owner`, `do_update`... |
| `toolkit_copy_files` | `[]` | Files to copy: `src`, `dest`, and optionally `owner`, `group`, `mode`. |
| `toolkit_sync_dirs` | `[]` | Directories to synchronize: `src`, `dest`. `delete` defaults to `true`: extra files in `dest` are removed. |
| `toolkit_run_commands` | `[]` | Shell commands to run: `cmd`, and optionally `chdir`, `executable`, `owner`. |

## Examples

```yaml
---
- hosts: system_toolkit
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_toolkit # or lotusnoir.base.system_toolkit
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
