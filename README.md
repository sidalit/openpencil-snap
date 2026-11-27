<div align="center">

<img src="snap/gui/openpencil.png" alt="OpenPencil logo" width="128" />

# OpenPencil

**An AI-native vector design tool that turns designs into code.**

[![openpencil](https://snapcraft.io/openpencil/badge.svg)](https://snapcraft.io/openpencil)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [OpenPencil](https://github.com/ZSeven-W/openpencil), a vector design editor with an AI assistant and code export.

</div>

---

## Getting Started

<a href="https://snapcraft.io/openpencil"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install openpencil
openpencil
```

Open **OpenPencil** from your application menu, or pass a `.op`, `.pen` or `.fig` file to `openpencil`.

The `op` command is `openpencil.cli`. It drives a running editor, or a windowless one for scripts:

```bash
openpencil.cli start --headless --file ~/design.op
openpencil.cli insert_node kind=rect name=Box x=10 y=20 width=100 height=60
openpencil.cli export --output ~/design.png
openpencil.cli stop
```

Run `sudo snap alias openpencil.cli op` to type `op` instead.

## Configure

There are no `snap set` options. Settings and API keys live in `~/snap/openpencil/current/.config/openpencil`, CLI sessions and SSH keys for Git remotes in `~/snap/openpencil/current`. Unsaved designs replaced from the home screen are kept in `~/Documents/OpenPencil/Autosave`.

| Optional access | Command |
| --- | --- |
| Designs and exports on removable storage | `sudo snap connect openpencil:removable-media` |

Updates come from the Snap Store; the in-app update check is turned off.

## Limitations

- Claude Code, Codex, OpenCode, Copilot and other local AI assistants are host programs the snap cannot start. Connect a provider with an API key.
- One-click MCP setup and `openpencil.cli install` write into the snap's own home, where host agents do not look. Enable the live MCP server in Settings and add its URL, `http://127.0.0.1:3100/mcp` by default, to your agent yourself.
- Hosted sign-in and public-relay collaboration are unavailable in the source-only build.
- `.op` and `.pen` files are not associated with the app; open them from OpenPencil or with `openpencil <file>`.

## Build

```bash
git clone https://github.com/sidalit/openpencil-snap.git
cd openpencil-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/openpencil-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/ZSeven-W/openpencil/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/openpencil-snap/blob/main/LICENSE).
