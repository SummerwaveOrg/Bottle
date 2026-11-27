# SummerwaveOrg/Bottle

Summerwave 的**载荷**（payload）仓库：每个包一个 Release，tag 就是包名，
资产是 `<包名>@<版本>.macos-<arm64|amd64>.tar.bz2`。

- 归档根是「版本目录的内容」（`bin/` `lib/` `include/` …），与 `Shore/<名>/<版本>/` 同构
- 由 `MacWaveOrg/Ports` 从上游源码编出，构建时就重定位到 `@loader_path` 并签名
- 索引（`SummerwaveOrg/SeaLane`）里的记录用 `sha256` 锁死这里的字节

4.x 的等价仓库是 `MacWaveOrg/Bottle`，已冻结。

# 🌊 License

This repository is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE)
file for the full text, and [NOTICE](NOTICE) for the attribution note.

The release assets are third-party software built from upstream sources: **each package keeps
its own license**, which is not covered by the Apache License above. See
`wave info <package>` and the upstream project's own release notes.
