# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project adheres to
[Semantic Versioning](https://semver.org/).

Versioning is independent of wol-manager: a release happens only when this app
changes, never because wol-manager was bumped.

## [Unreleased]

## [1.0.1] - 2026-12-04

The `Add` button of Hosts, Host lists and Users opens the full form. Before,
it came with a text field without a label, for the identifier.

### Changed

- In Hosts, Host lists and Users, the `Add` button is alone below the table, and it opens the full form. The identifier is the first field of this form, with its rules. The text field without a label next to the button is removed.

## [1.0.0] - 2026-12-04

First release. The package needs `wol-manager` and OpenWrt 25.12 or later
(apk). It was tested with `wol-manager` 1.0.0.

### Added

- Page `Services > WoL Manager`: settings, hosts, host lists, users and the lists each user can wake.
- `Generate` button: creates a token through the `wol-manager` rpcd plugin and shows it once.
- ACL `luci-app-wol-manager`, limited to the `wol_manager` configuration, host hints and `token_new`.
- French translation.

[Unreleased]: https://github.com/raspbeguy/luci-app-wol-manager/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/raspbeguy/luci-app-wol-manager/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/raspbeguy/luci-app-wol-manager/releases/tag/v1.0.0
