# Quacken firmware: alpha releases

Unofficial fork of [Nuclear-Squid/zmk-keyboard-quacken](https://github.com/Nuclear-Squid/zmk-keyboard-quacken), running the release process proposed in [OneDeadKey/zmk-config-aekeynox#180](https://github.com/OneDeadKey/zmk-config-aekeynox/issues/180) until upstream reviews it.
The keyboard definition is upstream's `main`, synced daily. Once upstream adopts the process, this fork points to the official releases and is archived.

## Use it

Download the firmware from the [releases](https://github.com/bitxikeria/zmk-keyboard-quacken/releases): one zip per board, layout and OS, holding 8 firmware variants (hold-tap flavors, with and without Vim navigation).
Flashing instructions: [upstream README](https://github.com/Nuclear-Squid/zmk-keyboard-quacken#flash).

To build your own configuration instead, create a repo from [zmk-config-aekeynox-template](https://github.com/bitxikeria/zmk-config-aekeynox-template).

## Differences from the proposed process

| Proposed process | This fork | Why |
| --- | --- | --- |
| Releases from `Nuclear-Squid/zmk-keyboard-quacken`, embedding `OneDeadKey/zmk-config-aekeynox` | Releases from `bitxikeria/zmk-keyboard-quacken`, embedding [`bitxikeria/zmk-config-aekeynox`](https://github.com/bitxikeria/zmk-config-aekeynox) | The release PRs await review upstream. |
| Release workflow on `main` | Release workflow on `release`: upstream `main` plus the release PR | `main` stays identical to upstream. |
| Stable `vX.Y.Z` and beta `vX.Y.Z-beta.N` releases | Alpha pre-releases only, `v1.1.0-alpha.N` | The process is a draft; the firmware content is upstream's. |
| Dependencies pinned to protected tags | Dependencies follow their `aekeynox` branch | The tags must be created in the maintainers' repos. |

Each release names the Ækeynox version it embeds. Its zips do not change once published; its `manifest.lock.yml` lists the exact commit of every module it was built from.

## Issues

- Keymap and firmware: [Ækeynox issues](https://github.com/OneDeadKey/zmk-config-aekeynox/issues); keyboard hardware and definition: [upstream issues](https://github.com/Nuclear-Squid/zmk-keyboard-quacken/issues).
- Releases and versions: [this fork's issues](https://github.com/bitxikeria/zmk-keyboard-quacken/issues).
