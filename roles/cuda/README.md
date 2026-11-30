NVIDIA CUDA
=================

Install the driver for NVIDIA GPUs and the CUDA toolkit. Supports both the open and proprietary drivers.

Requirements
------------

None.

Role Variables
--------------

```yaml
cuda_driver_version: ""
```
Branch version of the driver. Only provide the major branch version.

When the installed driver is of another branch or flavor (open/proprietary), all driver packages are purged before the requested driver is installed. Packages that depend on the driver (e.g. `nvidia-gds`, the `cuda` meta package) are removed with it; the role reinstalls the ones it manages.

```yaml
cuda_driver_use_proprietary: true
```
Boolean indicating to use the Proprietary drivers (`true`) or the open-source drivers (`false`).

```yaml
cuda_driver_cuda_keyring_version: "1.1-1"
```
The version of the `cuda-keyring` package. This package installs the gpg keyring for network installs of nvidia software using apt. The version will stay the same for a long time, so it is pretty safe to keep it at the default.

```yaml
cuda_reboot: true
```
Reboot the host when the driver or toolkit setup changed. Set to `false` for containers, e.g. the molecule tests.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }
```

Testing
-------

The molecule scenarios test switching between driver branches and flavors in an `ubuntu:24.04` container. No GPU is needed: only the apt package state is verified, not the loaded kernel module.

| Scenario         | From               | To               |
|------------------|--------------------|------------------|
| `default`        | 590 proprietary    | 580 proprietary  |
| `branch-upgrade` | 580 proprietary    | 590 proprietary  |
| `flavor-switch`  | 580 proprietary    | 580 open         |

```sh
molecule test               # default scenario
molecule test --all         # all scenarios
```

License
-------

MIT

Author Information
------------------

This role was created in 2026 by [Geert Roks](https://github.com/GeertRoks), maintainer for Heterogeneous Accelerated Compute Cluster (HACC) at the ETH Zürich, Systems Group.
