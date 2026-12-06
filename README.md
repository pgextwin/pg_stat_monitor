> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_stat_monitor` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_stat_monitor/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_stat_monitor — Windows x64

[日本語](README_ja.md) | English

This repository provides **unofficial Windows x64 binaries** for [pg_stat_monitor](https://github.com/percona/pg_stat_monitor). Time-bucketed PostgreSQL query statistics.

## Download and compatibility

Get the [latest published Release](https://github.com/pgextwin/pg_stat_monitor/releases/latest) or [browse all Releases](https://github.com/pgextwin/pg_stat_monitor/releases). Published packages for PostgreSQL **14–18** are listed in the [pgextwin catalog](https://pgextwin.github.io/website/en/). Download the ZIP matching your PostgreSQL major version. PostgreSQL 14 community support ends November 12, 2026; historical downloads may remain available.

## Installation

1. Back up your PostgreSQL environment and check [upstream installation requirements](https://github.com/percona/pg_stat_monitor).
2. Stop PostgreSQL before replacing files. Extract the ZIP for your PostgreSQL major and copy the packaged lib/ and share/extension/ files into the matching PostgreSQL installation directories.
3. Add pg_stat_monitor to shared_preload_libraries in postgresql.conf, following the upstream documentation. Start or restart PostgreSQL.
4. Run CREATE EXTENSION pg_stat_monitor; in the database where the extension is needed.

Verify downloaded files using SHA256SUMS.txt from the Release. Review the Release for SPDX SBOMs, vulnerability reports and signed attestations. Test in a non-production environment before deployment.

## License and support

Consult [upstream pg_stat_monitor](https://github.com/percona/pg_stat_monitor) for SQL usage, settings, permissions, and limitations. pgextwin is an independent community package and is not an official upstream distribution. Refer to the included license.
