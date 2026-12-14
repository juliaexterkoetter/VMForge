# Delivery log — 11/13/2026

🌐 [Português](ENTREGAS.md) · **English** · [Español](ENTREGAS.es.md)

Development preserved the existing code, local changes and the original image. No changing operations were run on real VMs, and no real SSH provisioning was done.

| Delivery | Branch and commits | Main files | Local validation | PR |
|---|---|---|---|---|
| A/B — preservation and extraction | `suporte-multiplos-extratores`: `e36675f`, `8c740f5` | `config.py`, new `extraction.py`, `test_extraction.py`, README; normalization in the four files already prepared by the user | 20 initial tests; then 38, including real 7-Zip and tar on small archives | [#3](https://github.com/juliaexterkoetter/VMForge/pull/3) |
| C/E — protection and validation | `protecao-maquinas-existentes`: `b3ccdb1` | new `appliance.py`, `config.py`, `providers/virtualbox.py`, `test_protection.py` | 53 tests, UUID protection, XML/VDI and conflicts | [#4](https://github.com/juliaexterkoetter/VMForge/pull/4) |
| D — wizard and dry run | `melhorias-assistente-criacao`: `9d48e98` | `wizard.py`, `cli.py`, `config.py`, provider and `test_wizard.py` | 66 tests; dry run with the original image/VirtualBox 7.2.22 without changes | [#5](https://github.com/juliaexterkoetter/VMForge/pull/5) |
| E/F — isolation and regressions | `isolamento-imagens-importadas`: `b6b5d00`, `9658e34`, `bedf52b` | `appliance.py`, wizard/configuration, isolation and detection tests | 71 tests on Windows; WSL: 68 passed, three skipped | [#6](https://github.com/juliaexterkoetter/VMForge/pull/6) |
| E — SSH robustness | `robustez-provisionamento-ssh`: `9ec8f7f` | `provisioners/kali.py`, `test_ssh.py` | 76 tests on Windows; five new simulated-channel cases | [#7](https://github.com/juliaexterkoetter/VMForge/pull/7) |

PRs #3 to #7 were merged after the four Windows/Ubuntu, Python 3.12/3.14 jobs passed. Details of the documentation/packaging delivery are updated on GitHub; see the checks and the final run report. No real creation result was inferred from tests with mocks.

## Preservation

The untracked file `ubprocess` contained only the help text of the `less` pager. A copy was kept outside the repository and compared by hash before it was removed. The initial local state of `config.py` and its diff were also preserved.

During the first sync, LF attributes revealed CRLF in old commits. The difference was shown to be line endings only, kept in a stash, and the fast-forward was done without discarding content. This preservation stash was kept; it does not represent a pending feature.

## Issues found in testing and resolved

- The Windows 7-Zip manifest uses backslash separators. The first integration rejected them; normalization now happens before path validation, keeping the traversal/UNC/drive-letter blocking.
- A detection test depended on the real PATH in WSL. The lookup is now explicitly simulated.
- The real XML uses VirtualBox's default namespace; writing now preserves it and the fixtures use the namespace.

## Limits of the evidence

The extraction tests use small archives; the VDI tests use synthetic headers and check invariants, not a bootable operating system. The original image was only inspected read-only: manifest and 3011-byte XML in memory. The 16,828,924,928-byte VDI was not extracted in this validation.

The source is kept read-only and the copy gets new identities. The UUID-changing code depends on the VDI 1.1 layout and was checked against the [official source code](https://github.com/VirtualBox/virtualbox/blob/main/src/VBox/Storage/VDICore.h). Differencing disks, snapshot chains and direct `.vbox` import are not supported.

Real creation, boot, Guest Additions, SSH, updates, snapshot and hands-on evaluation with NVDA remain separate validations. The version remains a candidate until these checks are completed with the user's authorization.
