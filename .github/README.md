<p align="center">
  <img src="fork.svg" width="112" height="96" alt="">
</p>

<h1 align="center">GNU Binutils &amp; GDB · Fork guide</h1>

<p align="center">
  <a href="../README">Upstream README</a> ·
  <a href="../binutils/README">Binutils</a> ·
  <a href="../gdb/README">GDB</a> ·
  <a href="https://github.com/gnutools/binutils-gdb">Parent mirror</a>
</p>

**Looking for Xtensa FDPIC?** Use [`xtensa-fdpic-esp32s3`](https://github.com/JamesLinYJ/binutils-gdb/tree/xtensa-fdpic-esp32s3).
This is an unofficial fork. The `master` branch is a snapshot of the GNU sources
without the experimental changes.

```sh
git clone --depth 1 --branch xtensa-fdpic-esp32s3 \
  https://github.com/JamesLinYJ/binutils-gdb.git binutils-xtensa
```

## What changes on the experimental branch?

The branch adds support for function descriptor position-independent code (FDPIC)
to the Xtensa assembler and linker. On this branch, `readelf` also identifies the Xtensa FDPIC ABI.

| Area | What to look for | Regression fixture |
| --- | --- | --- |
| Assembler | How symbolic `movi` operands become literal relocations | [`fdpic-movi.d`](https://github.com/JamesLinYJ/binutils-gdb/blob/xtensa-fdpic-esp32s3/gas/testsuite/gas/xtensa/fdpic-movi.d) |
| ELF relocations | Distinct IDs for the experimental `SYM32` (71) and upstream `PDIFF_ULEB128` (63) | [`fdpic-reloc-numbers.d`](https://github.com/JamesLinYJ/binutils-gdb/blob/xtensa-fdpic-esp32s3/gas/testsuite/gas/xtensa/fdpic-reloc-numbers.d) |
| Linker | Separate executable and writable load segments for Xtensa Linux | [`separate-code.d`](https://github.com/JamesLinYJ/binutils-gdb/blob/xtensa-fdpic-esp32s3/ld/testsuite/ld-xtensa/separate-code.d) |

For build instructions and bug reporting, use the component guides above.
Licensing varies by component; see the source headers and accompanying `COPYING*` files.
