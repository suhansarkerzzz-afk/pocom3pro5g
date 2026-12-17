# Build machine requirements

AxionOS 23.2 is a full Android 16 source build. It cannot be compiled on the POCO phone itself, and a normal Windows PowerShell session is not a supported build environment. Use a 64-bit x86 Linux machine (Ubuntu LTS is the practical choice).

## Recommended resources

| Resource | Practical target |
|---|---:|
| CPU | Modern x86_64, 12+ cores preferred |
| RAM | 64 GB recommended |
| Free SSD space | At least 400 GB before checkout/build |
| Internet | Stable, unmetered or high data allowance |
| OS | 64-bit Ubuntu LTS |

LineageOS's current build guidance for Android 21+ lists 64 GB RAM and 400 GB storage. Less RAM may work with lower parallelism and swap, but can be very slow or fail during linking. Reserve extra disk if using ccache.

## Important

- Do not start a full `repo sync` until the target disk has enough free space.
- Keep the source tree on a Linux filesystem (not a Windows-mounted NTFS path) for reliability and performance.
- GitHub Actions free runners are not a realistic substitute for a persistent Android ROM build machine of this size.
- WSL2 can provide Linux tools on Windows, but it does not remove the RAM, SSD, or build-time requirements.
- The full source checkout is large; the initial sync may take hours and consume substantial network data.

## Before syncing

Run these on the Linux build machine and record the output:

```bash
uname -m
lsb_release -a
free -h
df -h /
nproc
```

Proceed only when the architecture is `x86_64` and there is sufficient persistent disk space. Then follow the source-sync manifest and porting notes in this repository.
