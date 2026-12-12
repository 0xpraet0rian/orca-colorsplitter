# Orca Cloud plugin file naming

Orca Cloud expects every plugin file (`.py` or `.whl`) to end with a supported OS and architecture suffix before the
extension, for example `my_plugin_win_x86_64.py`. Source: https://cloud.orcaslicer.com/wiki/ (section "Before you begin").
Uploads accept only `.py` and `.whl`, up to 20 files and 100 MB per file.

Pattern: `<name>_<suffix>.py` or `<name>_<suffix>.whl`

Supported suffixes:

| OS      | Suffixes                                                  |
|---------|-----------------------------------------------------------|
| Windows | `win_x86_64`, `win_arm64`, `win`                          |
| Linux   | `linux_x86_64`, `linux_arm64`, `linux`                    |
| macOS   | `macosx_arm64`, `macosx_x86_64`, `macosx_universal`, `macosx` |
| Any     | `any` (for example `my_plugin_any.py`)                    |

Not accepted (rejected on upload): `macos_arm64`, `macos_x86_64`, `linux_aarch64`, `darwin_*`.

For a plugin that is pure Python, ship the same file once per platform with the suffix changed (or a single `_any` file),
and keep all copies identical in content.
