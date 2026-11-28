# Migrate to btrc's restructured standard library (Wave 10)

## What changed

Nineteen of the 23 `.btrc` sources went through btrc's migration codemod (`python3 -m src.devex.migrate`); five were then finished by hand. The manifests, `btrc.lock` and the Nix files are unchanged.

Codemod:

- Imports moved: `Library.FileSystem`, `Library.Process`, `Library.Platform`, `Library.Console` and `Library.CLI` now live under `Library.System.*`; `Library.Pattern` under `Library.Core.Text.*`; `Library.TOML` under `Library.Core.Data`. Imports of prelude modules (`Vector`, `Map`, `Bytes`, `JSON`, `DateTime`, `Timer`, and `Strings` since the improved codemod of btrc `8525f5920`) are gone.
- `.len`, `.len()` and `.length()` are now the `.length` property.
- `a.equals(b)` is now `a == b`, and `new Vector<T>()` is `[]`.

By hand:

| Old | Now | Where |
| --- | --- | --- |
| `Pattern.matches(pattern, path)` | `Glob.matches(pattern, path)`: the class was renamed with its module | `src/lib/DiffScanner.btrc` |
| `JSONValue.readFile(path)` | `Path.readJSON(path)` | `src/lib/DiffScanner.btrc`, `src/lib/Settings.btrc` |
| `int main(int argc, char** argv)` with `CLIArgs(argc, argv)` | `int main(Vector<string> given)` with `CLIArgs.from(given)` (the constructor is private now) | `src/Immutability.btrc`, `tests/reset/Main.btrc`, `tests/scale/Main.btrc` |

## What was checked

With the Python reference compiler of the new btrc tree (btrc `8525f5920`: main plus the stdlib and codemod fix pass, on macOS aarch64), and btrc's testkit linked at `tests/testkit`. The first pass used `a299d644c` and had the same results; the fix pass needs no change to these sources:

| Entry | Transpile | Further |
| --- | --- | --- |
| `src/Immutability.btrc` | no diagnostics | the C compiles with `cc -std=c11 ... -lm -lpthread`, as `nix/package.nix` builds it, and `immutability --help` prints the usage |
| `tests/unit/PathsTests.btrc` | no diagnostics | compiled and run on macOS: `PASS: immutability_paths` |
| `tests/unit/OwnershipTests.btrc` | no diagnostics | compiled and run on macOS: `PASS` |
| `tests/unit/LeftoversTests.btrc` | no diagnostics | compiled and run on macOS: `PASS` |
| `tests/reset/Main.btrc` | no diagnostics | not run (VM scenario) |
| `tests/scale/Main.btrc` | no diagnostics | not run (VM scenario) |

The link plan for `src/Immutability.btrc` lists no native source, library or pkg-config entry, so the one-file `$CC` build in `nix/package.nix` still fits the new stdlib.

For the Linux target the same compiler ran with `--target linux-aarch64` against a scratch sysroot: symlinks to the glibc, kernel-header and libX11 store paths this Mac already holds, with cflags-only pkg-config stand-ins. That type-checks and lowers the Linux providers of the stdlib and reads the real native headers. It compiles and links nothing. All six entries transpile for Linux with no diagnostics.

## What was not checked

- The program runs in a Linux initrd against btrfs. The macOS build and unit runs above exercise the path, ownership and leftover logic, not a reset. `vm-reset-clean`, `vm-reset-empty` and `vm-scale` need KVM and the new btrc as the flake input.
- The Linux C build was not made: the C emitted for Linux was not compiled or linked.

## Remaining steps

1. Bump the `btrc` flake input to the revision that lands the restructured stdlib (`nix flake update btrc`) and commit `flake.lock`.
2. `nix flake check --no-build` (the `lint` job).
3. `ci/checks.sh unit` (`unit-tool`).
4. `ci/checks.sh vm` on a Linux machine with KVM (`vm-reset-clean`, `vm-reset-empty`, `vm-scale`).

## Merge order

This repository is a flake input of schiffy91/nixos. Merge this branch before the nixos migration bumps its `immutability` input, and after btrc itself lands.
