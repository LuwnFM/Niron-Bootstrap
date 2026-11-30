<div align="center">

# NIRON · BOOTSTRAP

**Воспроизводимая нативная сборка без сети.**

[![Bootstrap CI](https://github.com/luwn-dev/Niron-Bootstrap/actions/workflows/bootstrap.yml/badge.svg)](https://github.com/luwn-dev/Niron-Bootstrap/actions/workflows/bootstrap.yml) · [Скачать](https://github.com/luwn-dev/Niron-Bootstrap/releases) · [English](README.md)

</div>

Niron Bootstrap воспроизводит инструменты Genesis из проверенного 250-байтового G0 для Linux x86-64. Проверяет NAS0/HEX, сравнивает независимые именованные и индексированные пути компоновки и запускает полученный ELF (код 42). Это автономный bootstrap, не самохостящийся компилятор Niron.

## Быстрый старт (Linux x64)

Из исходного дерева или офлайн-комплекта с подходящим G0:

```sh
python3 -c 'from pathlib import Path; Path("g0").write_bytes(bytes.fromhex(Path("vendor/genesis/genesis/seed/x86_64-linux.hex").read_text()))'
chmod +x g0
scripts/bootstrap.sh ./g0 ./build
(cd build && sha256sum -c SHA256SUMS)
```

Python — только один способ первоначальной записи байтов. После G0 необходимы ядро и загрузчик Linux, POSIX shell, GNU cat, chmod, cmp, dirname, mktemp, mv, rm и sha256sum. Сеть, метаданные Git и сторонний компилятор не нужны. Выходной каталог должен быть новым; при ошибке опубликованный результат сохраняется.

## Что воспроизводится

- G0, Unified NAS, P0/P1/P2, размещение L1 и релокации L0.
- Побайтово одинаковый ELF из индексированного пакета и обоих именованных путей.
- SHA-256 и повторяемая сборка из обычного архива исходников.

Полный снимок [Genesis](https://github.com/luwn-dev/Niron-Genesis) закреплён в [GENESIS_REVISION](vendor/GENESIS_REVISION) и не загружается во время сборки. CI выполняет две сборки и проверяет ошибки. Далее — интеграция [Crystal B0/E0](https://github.com/luwn-dev/Niron-SDO) и минимальный самохостящийся компилятор. [Дорожная карта](https://github.com/luwn-dev/.github/blob/main/ROADMAP.md).

## Лицензия

[Apache License 2.0](LICENSE). Закреплённый Genesis распространяется под той же лицензией ([копия](vendor/genesis/LICENSE)). Исходный снимок не изменён, кроме добавления лицензии; первоначальная ревизия сохранена в GENESIS_REVISION.
