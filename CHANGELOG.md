# Changelog

All notable changes to the Board plugin will be documented in this file.

The format follows [Conventional Commits](https://www.conventionalcommits.org/).

## [1.1.1](https://github.com/agent-of-empires/plugin-kanban/compare/v1.1.0...v1.1.1) (2026-12-30)


### Bug Fixes

* **hooks:** allow Git merge and autosquash messages ([#60](https://github.com/agent-of-empires/plugin-kanban/issues/60)) ([506c2a7](https://github.com/agent-of-empires/plugin-kanban/commit/506c2a79407e5ce8df51784d1fe72ee72e2168a3))

## [1.1.0](https://github.com/agent-of-empires/plugin-kanban/releases/tag/v1.1.0) - 2026-12-18



### Features

- Open sessions in split view on the board (api_version 43) in [#39](https://github.com/agent-of-empires/plugin-kanban/pull/39) by [@njbrake](https://github.com/njbrake) ([`659dd20`](https://github.com/agent-of-empires/plugin-kanban/commit/659dd20b21f6f80aea0a9939044286fa2b30ef56))



**Full Changelog**: https://github.com/agent-of-empires/plugin-kanban/compare/v1.0.0...v1.1.0

## [1.0.0](https://github.com/agent-of-empires/plugin-kanban/releases/tag/v1.0.0) - 2026-10-19



### Bug Fixes

- **page:** Unread Sessions land in Action needed and show an unread dot in [#30](https://github.com/agent-of-empires/plugin-kanban/pull/30) by [@Seluj78](https://github.com/Seluj78) ([`cf297d9`](https://github.com/agent-of-empires/plugin-kanban/commit/cf297d9dff2f4866abd182a744611dd6189ee157))


### Features

- **worker:** Persist Stage in session.meta and Board config in plugin.storage, publish a snapshot in [#14](https://github.com/agent-of-empires/plugin-kanban/pull/14) by [@Seluj78](https://github.com/Seluj78) ([`7917ea0`](https://github.com/agent-of-empires/plugin-kanban/commit/7917ea0013f4ad7d3634431ccffb0906a8e0e9ba))
- **page:** Board with default Columns, Cards and Stage/Signal resolution in [#15](https://github.com/agent-of-empires/plugin-kanban/pull/15) by [@Seluj78](https://github.com/Seluj78) ([`eb6939d`](https://github.com/agent-of-empires/plugin-kanban/commit/eb6939d974d57c9a037e1339aab72820cd30f440))
- **page:** Search the Board with per-Column match counts in [#16](https://github.com/agent-of-empires/plugin-kanban/pull/16) by [@Seluj78](https://github.com/Seluj78) ([`525f09a`](https://github.com/agent-of-empires/plugin-kanban/commit/525f09ac83b874f19ec4e56cfe52fa1322693d63))
- **page:** Add, rename, reorder and delete Board Columns in [#17](https://github.com/agent-of-empires/plugin-kanban/pull/17) by [@Seluj78](https://github.com/Seluj78) ([`1a442db`](https://github.com/agent-of-empires/plugin-kanban/commit/1a442dbecfc7466ba9f02b021fd92daa98505ddf))
- **page:** Drag Cards and "Move to" to set a Session's Stage in [#18](https://github.com/agent-of-empires/plugin-kanban/pull/18) by [@Seluj78](https://github.com/Seluj78) ([`173131e`](https://github.com/agent-of-empires/plugin-kanban/commit/173131e8979c7c919efa438644e9566e4cdd30ab))
- **page:** Phone layout for the Board in [#19](https://github.com/agent-of-empires/plugin-kanban/pull/19) by [@Seluj78](https://github.com/Seluj78) ([`ca0e203`](https://github.com/agent-of-empires/plugin-kanban/commit/ca0e2039ed2b1e2a7b76d968fff2a4135a8680b0))
- **page:** Column enter-actions archive or trash on drop in [#20](https://github.com/agent-of-empires/plugin-kanban/pull/20) by [@Seluj78](https://github.com/Seluj78) ([`f52cca8`](https://github.com/agent-of-empires/plugin-kanban/commit/f52cca88953103ecb276245f9b1a7e45b2853294))
- **page:** Rule builder for Signal columns in [#21](https://github.com/agent-of-empires/plugin-kanban/pull/21) by [@Seluj78](https://github.com/Seluj78) ([`defd011`](https://github.com/agent-of-empires/plugin-kanban/commit/defd01178e91e57abfca8e3e20b9d9990d85739a))
- **page:** Import and export Board config as JSON in [#22](https://github.com/agent-of-empires/plugin-kanban/pull/22) by [@Seluj78](https://github.com/Seluj78) ([`09a2a3d`](https://github.com/agent-of-empires/plugin-kanban/commit/09a2a3dbe49ab287cd50a1b540cc16ceabcf4612))
- **page:** Cards like sidebar rows, and Rules on plugin filter facets in [#24](https://github.com/agent-of-empires/plugin-kanban/pull/24) by [@Seluj78](https://github.com/Seluj78) ([`7904be1`](https://github.com/agent-of-empires/plugin-kanban/commit/7904be1a61290fb218af210d0bcc2bd33d9f81c9))
- **page:** One-click message on a Column in [#28](https://github.com/agent-of-empires/plugin-kanban/pull/28) by [@Seluj78](https://github.com/Seluj78) ([`1ebff20`](https://github.com/agent-of-empires/plugin-kanban/commit/1ebff206ac0aee44da748b55f7901b98102014cf))
- **page:** Dashboard session menu on Cards and split view selection in [#29](https://github.com/agent-of-empires/plugin-kanban/pull/29) by [@Seluj78](https://github.com/Seluj78) ([`9392cc5`](https://github.com/agent-of-empires/plugin-kanban/commit/9392cc55e7a43789598424b5231adbc4e4d1d338))
- **page:** Status condition value is a dropdown in [#31](https://github.com/agent-of-empires/plugin-kanban/pull/31) by [@Seluj78](https://github.com/Seluj78) ([`0b68c83`](https://github.com/agent-of-empires/plugin-kanban/commit/0b68c83f91a6e1b5e20383acf86fc9c0a6fffac1))
- **page:** Remove the Stage chip from Cards in [#32](https://github.com/agent-of-empires/plugin-kanban/pull/32) by [@Seluj78](https://github.com/Seluj78) ([`c8dee48`](https://github.com/agent-of-empires/plugin-kanban/commit/c8dee4870d27d67e6d204d70a155472b02ca83bf))
- **page:** Make the split view's selected Card stand out in [#33](https://github.com/agent-of-empires/plugin-kanban/pull/33) by [@Seluj78](https://github.com/Seluj78) ([`57e207a`](https://github.com/agent-of-empires/plugin-kanban/commit/57e207a565db1c759f5108900ad4599287a1b05e))


### Other

- Initial commit by [@Seluj78](https://github.com/Seluj78) ([`fc56b13`](https://github.com/agent-of-empires/plugin-kanban/commit/fc56b136e9a3985c120f0f14535dce092e1e7190))
