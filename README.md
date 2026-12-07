# cephcsi (x86-64-v2)

**English** | [Українська](README.uk.md) | [Русский](README.ru.md)

The official [ceph-csi](https://github.com/ceph/ceph-csi) driver image, **rebuilt on Rocky Linux 9** so it runs on
**x86-64-v2** CPUs. Upstream v3.18.x images are built on Rocky Linux 10, whose baseline is x86-64-v3 (AVX2); on older
CPUs (e.g. Intel Atom C3758R) every cephcsi container exits with
`Fatal glibc error: CPU does not support x86-64-v3`.

Nothing else changes: same upstream source tag, same upstream Dockerfile, same Ceph release (Tentacle) — only the
base images and the Ceph package repo switch from el10 to el9. See [build.env](build.env).

Image: `ghcr.io/extoor/cephcsi:<ceph-csi-version>-el9` (a rebuild of the same version: `-el9-r2`, `-el9-r3`, …),
linux/amd64 + linux/arm64, built natively on GitHub runners by [.github/workflows/image.yml](.github/workflows/image.yml).

## Use with the official manifests (kustomize)

```yaml
images:
  - name: quay.io/cephcsi/cephcsi
    newName: ghcr.io/extoor/cephcsi
    newTag: v3.18.2-el9
```

Check the CPU level of a node: `/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v` (`supported` next to v2/v3).

## New ceph-csi version

1. Set `CEPHCSI_VERSION` in [build.env](build.env) (check upstream `build.env` for base image / Ceph changes).
2. Push to `main` (builds `sha-…`), then tag a release: `git tag v3.18.3-el9 && git push --tags`.
3. Set the new tag in the kustomization and upgrade as usual (one minor version at a time).
