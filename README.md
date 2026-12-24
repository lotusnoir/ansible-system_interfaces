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
| debian11 | 37.0 s | 26.9 s | 1 |
| debian12 | 21.7 s | 11.2 s | 1 |
| debian13 | 43.2 s | 27.2 s | 1 |
| oraclelinux10 | 11.3 s | 9.2 s | 1 |
| oraclelinux8 | 65.4 s | 29.7 s | 1 |
| **Mean** | **35.7 s** | **20.8 s** | 5 |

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
