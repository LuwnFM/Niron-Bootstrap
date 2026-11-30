<div align="center">

# NIRON · BOOTSTRAP

**Reproduce the native toolchain offline.**

[![Bootstrap CI](https://github.com/luwn-dev/Niron-Bootstrap/actions/workflows/bootstrap.yml/badge.svg)](https://github.com/luwn-dev/Niron-Bootstrap/actions/workflows/bootstrap.yml) · [Downloads](https://github.com/luwn-dev/Niron-Bootstrap/releases) · [Русский](README.ru.md)

</div>

Niron Bootstrap rebuilds native Genesis tools from an audited 250-byte Linux x86-64 G0 seed. It verifies canonical NAS0/HEX reproduction, compares independent named and indexed linking paths and executes the same linked ELF (exit 42). It is an offline bootstrap kit, not a self-hosting Niron compiler.

## Quick start (Linux x64)

From the source checkout or offline kit, supply the matching G0 binary:

```sh
python3 -c 'from pathlib import Path; Path("g0").write_bytes(bytes.fromhex(Path("vendor/genesis/genesis/seed/x86_64-linux.hex").read_text()))'
chmod +x g0
scripts/bootstrap.sh ./g0 ./build
(cd build && sha256sum -c SHA256SUMS)
```

The Python command is only one possible initial byte writer. After G0, the script requires the Linux kernel/ELF loader, POSIX shell and GNU cat, chmod, cmp, dirname, mktemp, mv, rm and sha256sum. No network, Git metadata or external compiler is needed. The output directory must not already exist. A failed build never replaces a published result.

## What is reproduced

- G0, Unified NAS, P0/P1/P2 named-module tools, L1/L0 layout and relocation.
- Identical ELF bytes from the original indexed fixture and both named paths.
- SHA-256 manifest and repeatable builds from a plain source archive.

The complete [Genesis](https://github.com/luwn-dev/Niron-Genesis) source snapshot is pinned by [GENESIS_REVISION](vendor/GENESIS_REVISION), not dynamically fetched at build time. CI rebuilds twice and tests failures. Next: incorporate the restricted [Crystal B0/E0](https://github.com/luwn-dev/Niron-SDO) chain and a minimal self-hosting compiler. [Roadmap](https://github.com/luwn-dev/.github/blob/main/ROADMAP.md).

## License

[Apache License 2.0](LICENSE). The pinned Genesis code is distributed under the same license ([copy](vendor/genesis/LICENSE)). The pinned snapshot is unchanged except for this license overlay; its original revision remains in GENESIS_REVISION.
