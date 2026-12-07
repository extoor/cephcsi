# cephcsi (x86-64-v2)

[English](README.md) | **Українська** | [Русский](README.ru.md)

Офіційний образ драйвера [ceph-csi](https://github.com/ceph/ceph-csi), **перезібраний на Rocky Linux 9**, щоб він
працював на процесорах **x86-64-v2**. Образи upstream v3.18.x зібрані на Rocky Linux 10, базовий рівень якого —
x86-64-v3 (AVX2); на старіших процесорах (наприклад, Intel Atom C3758R) кожен контейнер cephcsi завершується з
`Fatal glibc error: CPU does not support x86-64-v3`.

Більше нічого не змінюється: той самий тег вихідного коду upstream, той самий Dockerfile upstream, той самий реліз Ceph
(Tentacle) — лише базові образи й репозиторій пакетів Ceph переходять з el10 на el9. Див. [build.env](build.env).

Образ: `ghcr.io/extoor/cephcsi:<версія-ceph-csi>-el9` (перезбірка тієї ж версії: `-el9-r2`, `-el9-r3`, …),
linux/amd64 + linux/arm64, збирається нативно на раннерах GitHub через
[.github/workflows/image.yml](.github/workflows/image.yml).

## Використання з офіційними маніфестами (kustomize)

```yaml
images:
  - name: quay.io/cephcsi/cephcsi
    newName: ghcr.io/extoor/cephcsi
    newTag: v3.18.2-el9
```

Перевірити рівень процесора ноди: `/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v` (`supported` біля v2/v3).

## Нова версія ceph-csi

1. Вкажіть `CEPHCSI_VERSION` у [build.env](build.env) (перевірте `build.env` upstream на зміни базового образу / Ceph).
2. Запуште в `main` (збирає `sha-…`), потім поставте тег релізу: `git tag v3.18.3-el9 && git push --tags`.
3. Вкажіть новий тег у kustomization і оновіть як зазвичай (по одній мінорній версії за раз).
