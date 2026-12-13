# CodexSidecar downloads

CodexSidecar makes your Codex work easier to find, understand, and organize. It is a local-first desktop companion that works with the Codex data already on your device; chat uses your installed, configured Codex app-server.

Learn more at [codexsidecar.teambotics.app](https://codexsidecar.teambotics.app/).

This repository is the official download home for Linux releases. It does not contain the CodexSidecar source code.

## Windows

Install CodexSidecar from the [Microsoft Store](https://apps.microsoft.com/detail/9N6CLCF1STVL).

## Linux

Download the `.deb` from [Releases](https://github.com/Teambotics-Inc/codexsidecar-releases/releases).

### Requirements

- Ubuntu 24.04 or newer, or Debian 13 class, on amd64. Older distributions will not install this package.
- [Node.js](https://nodejs.org/) 22.5 or newer. Note that some distribution repositories ship an older Node.js, so install a current Node.js first if yours is below 22.5.
- Codex installed and configured on the same device.

### Install

```sh
sudo apt install ./codexsidecar_0.1.0_amd64.deb
```

Then open CodexSidecar from your applications menu.

This is a direct `.deb` download: it is unsigned, so apt may warn that it is a local package, and it does not auto-update. Check this repository for newer releases.

### Verify your download

Each release lists the SHA-256 of its package. For v0.1.0:

```sh
sha256sum codexsidecar_0.1.0_amd64.deb
# f01fc4ca0eafc89a497f64d76ff187660f63115604086a1463bcf6d99c5e75cc
```

## Privacy

[CodexSidecar privacy policy](https://www.teambotics.app/privacy/codexsidecar)
