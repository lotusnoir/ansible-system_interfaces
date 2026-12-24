# ansible-system_interfaces

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_interfaces-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_interfaces)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_interfaces.svg)](https://github.com/lotusnoir/ansible-system_interfaces/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_interfaces?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_interfaces)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_interfaces)](https://galaxy.ansible.com/lotusnoir/system_interfaces)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Configure network interfaces (forked from <https://github.com/michaelrigart/ansible-role-interfaces>)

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
| debian11 | 40.8 s | 24.6 s | 1 |
| debian12 | 13.9 s | 6.9 s | 1 |
| debian13 | 51.3 s | 21.2 s | 1 |
| oraclelinux10 | 6.5 s | 5.1 s | 1 |
| oraclelinux8 | 74.0 s | 47.2 s | 1 |
| oraclelinux9 | 31.2 s | 25.4 s | 1 |
| redhat10 | 7.0 s | 5.0 s | 1 |
| redhat8 | 65.0 s | 34.8 s | 1 |
| redhat9 | 30.0 s | 17.4 s | 1 |
| rocky10 | 6.8 s | 5.3 s | 1 |
| rocky8 | 67.1 s | 26.9 s | 1 |
| rocky9 | 29.8 s | 23.2 s | 1 |
| ubuntu22 | 54.7 s | 33.9 s | 1 |
| ubuntu24 | 43.5 s | 29.7 s | 1 |
| ubuntu26 | 11.4 s | 7.4 s | 1 |
| **Mean** | **35.5 s** | **20.9 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

## Examples

```yaml
---
- hosts: system_interfaces
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_interfaces # or lotusnoir.base.system_interfaces
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
