# cephcsi (x86-64-v2)

[English](README.md) | [Українська](README.uk.md) | **Русский**

Официальный образ драйвера [ceph-csi](https://github.com/ceph/ceph-csi), **пересобранный на Rocky Linux 9**, чтобы он
работал на процессорах **x86-64-v2**. Образы upstream v3.18.x собраны на Rocky Linux 10, базовый уровень которого —
x86-64-v3 (AVX2); на более старых процессорах (например, Intel Atom C3758R) каждый контейнер cephcsi завершается с
`Fatal glibc error: CPU does not support x86-64-v3`.

Больше ничего не меняется: тот же тег исходников upstream, тот же Dockerfile upstream, тот же релиз Ceph (Tentacle) —
только базовые образы и репозиторий пакетов Ceph переходят с el10 на el9. См. [build.env](build.env).

Образ: `ghcr.io/extoor/cephcsi:<версия-ceph-csi>-el9` (пересборка той же версии: `-el9-r2`, `-el9-r3`, …),
linux/amd64 + linux/arm64, собирается нативно на раннерах GitHub через
[.github/workflows/image.yml](.github/workflows/image.yml).

## Использование с официальными манифестами (kustomize)

```yaml
images:
  - name: quay.io/cephcsi/cephcsi
    newName: ghcr.io/extoor/cephcsi
    newTag: v3.18.2-el9
```

Проверить уровень процессора ноды: `/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v` (`supported` рядом с v2/v3).

## Новая версия ceph-csi

1. Укажите `CEPHCSI_VERSION` в [build.env](build.env) (проверьте `build.env` upstream на изменения базового образа / Ceph).
2. Запушьте в `main` (собирает `sha-…`), затем поставьте тег релиза: `git tag v3.18.3-el9 && git push --tags`.
3. Укажите новый тег в kustomization и обновите как обычно (по одной минорной версии за раз).
