NVIDIA CUDA
===========

Install the driver for NVIDIA GPUs, one or more CUDA toolkits and, optionally, NVIDIA GPUDirect Storage (GDS). Supports both the open and proprietary drivers. For every toolkit an Environment Modules modulefile is generated, so users can select a version with `module load cuda/<version>`.

Requirements
------------

- Ubuntu 22.04, 24.04 or 26.04 on x86\_64.
- Internet access to `developer.download.nvidia.com` (NVIDIA network apt repository).
- [Environment Modules](https://modules.readthedocs.io/) installed on the host to use the generated modulefiles.

Role Variables
--------------

```yaml
cuda_versions: []
```
CUDA toolkit versions to install, as quoted `"major.minor"` strings, e.g. `["12.8", "13.0"]`. This list is declarative: installed toolkits that are not listed are purged, including their component packages and `/usr/local/cuda-X.Y`. Leaving it empty therefore removes all toolkits from the host. A modulefile `cuda/<version>` is generated for every listed version, and modulefiles of removed versions are deleted. Toolkit changes do not reboot the host.

```yaml
cuda_install_gds: false
```
Install NVIDIA GPUDirect Storage (`nvidia-gds-X-Y`) for every version in `cuda_versions`. Only useful on hosts with GDS-capable storage. GDS ships the `nvidia-fs` kernel module, so installing or removing it reboots the host. When `false`, any installed GDS packages are purged.

```yaml
cuda_modulefiles_dir: /usr/share/modules/modulefiles/cuda
```
Directory in which the CUDA modulefiles are generated. Every file in this directory that is not a version from `cuda_versions` is removed.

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
The version of the `cuda-keyring` package. This package installs the gpg keyring for network installs of nvidia software using apt. The version will stay the same for a long time, so it is pretty safe to keep it at the default. It is only used when no `cuda-keyring` is installed yet; changing it does not upgrade an installed keyring.

```yaml
cuda_reboot: true
```
Reboot the host when a reboot is needed (see [Reboots](#reboots)). Set to `false` for containers, e.g. the molecule tests, or to reboot manually.

```yaml
cuda_driver_restrict_profiling_to_admin: true
```
Whether access to the NVIDIA GPU performance counters (needed by Nsight Compute / Nsight Systems profiling) is restricted to admin users. Set to `false` to let all users on the host profile; otherwise non-root users get `ERR_NVGPUCTRPERM`. This sets the `NVreg_RestrictProfilingToAdminUsers` module option in `/etc/modprobe.d/nvidia-profiling.conf`. The driver has no group-based option, so it applies to every user on the host. Note: NVIDIA restricts this by default because of CVE-2018-6260, a side channel through which counters can reveal other users' GPU activity. Changing this value rebuilds the initramfs and reboots the host.

Reboots
-------

The role reboots the host at most once, at the end of the run, and only when one of these changed:

- the driver branch or flavor (`cuda_driver_version`, `cuda_driver_use_proprietary`) or the driver packages;
- GDS packages (`cuda_install_gds`, or `cuda_versions` while GDS is enabled);
- the profiling setting (`cuda_driver_restrict_profiling_to_admin`), which also rebuilds the initramfs.

Adding or removing CUDA toolkits does not reboot.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
    - hosts: gpu_servers
      roles:
        - role: fpga_systems.ethz_sgs.cuda
          vars:
            cuda_driver_version: "580"
            cuda_versions: ["12.8", "13.0"]
```

Testing
-------

The molecule scenarios test switching between driver branches and flavors in an `ubuntu:24.04` container. No GPU is needed: only the apt package state of the driver is verified, not the loaded kernel module. The toolkit, GDS and modulefile logic is not covered by these scenarios.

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
