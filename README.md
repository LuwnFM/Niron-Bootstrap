# Niron Bootstrap

An offline Linux x86-64 bootstrap from the Niron Genesis seed. The
first milestone reproduces the assembler and native module linking
stages, then links and executes a small program. The named-module path
reproduces P0, P1 and P2 and compares the P0 and P2/P1 outputs before
L1/L0 linking. The result is identical to the original indexed fixture. The program
makes a cross-module call and exits with status 42.

[Русский](README.ru.md)

## Run from source

Supply the audited 250-byte Linux x86-64 G0 binary. One way to write its
initial bytes is with an independently trusted Python interpreter:

```sh
python3 -c 'from pathlib import Path; Path("g0").write_bytes(bytes.fromhex(Path("vendor/genesis/genesis/seed/x86_64-linux.hex").read_text()))'
chmod +x g0
scripts/bootstrap.sh ./g0 ./build
(cd build && sha256sum -c SHA256SUMS)
```

The destination must be a new directory under an existing, writable
parent. The script publishes it after reproduction checks and program
execution succeed. It stages intermediate files next to the final
destination so a failed build does not replace an earlier result.

After initial seed materialization, the build uses the Linux x86-64
kernel and ELF loader, a POSIX shell, and GNU `cat`, `chmod`, `cmp`
(Diffutils), `dirname`, `mktemp`, `mv`, `rm` and `sha256sum`. It
needs no network, Git checkout metadata, or additional compiler tools.
CI builds twice from a plain source archive and compares all outputs.

## Upstream and next milestone

[Genesis](https://github.com/luwn-dev/Niron-Genesis) is included under
`vendor/genesis/` as a pinned full-tree snapshot (initially imported via a squashed Git subtree). The commit is recorded
in [vendor/GENESIS_REVISION](vendor/GENESIS_REVISION). Update the full snapshot to a reviewed commit ID, verify the upstream tree hash, and run the offline checks again.

This milestone ends with a native ELF assembled from NAS0 fixtures.
The next milestone is a reproducible bridge to a pinned minimal C
compiler, starting with the dependencies and source subset needed
for M2-Planet. Compare with Stage0 only on a shared end artifact and
with the trust boundary stated for both builds.

## Current milestone

Genesis revision `4ad77572d8886bf023119edeefc92a513e475223`; vendored tree `63326c324507d7c3f00a72a1c420aea571ecdc2e` matches upstream. G0 + Unified NAS + P0/P1/P2 + L1/L0 are rebuilt and compared to their canonical images. P0 and P2/P1 name resolution produce identical indexed bundles; the final ELF matches the original path byte for byte. The Crystal B0/E0 profile lives in Niron-SDO and is a separate next integration step; the full self-hosting compiler is not yet implemented.
