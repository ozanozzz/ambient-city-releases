# Ambient City — Official Releases

**Binary distribution point for [Ambient City](https://ambientcity.xyz)** — a first-person narrative sandbox in a persistent shared city. Built with Godot 4.x.

> Source code lives in a private repository. This public repo contains **only compiled binaries and release notes** — no source.

## Download

- **Latest release:** https://github.com/ozanozzz/ambient-city-releases/releases/latest
- Website with mirrors + checksums: https://ambientcity.xyz/downloads/

## Verify your download

Each release publishes the zip's SHA-256. Verify before running:

```
certutil -hashfile ambient-city-<version>.zip SHA256
```

Compare the output against the hash published on the release page / downloads page.

## Windows SmartScreen note

The zip is **not code-signed** (cost-benefit decision, indie scale). Windows/Chrome may show a "unknown publisher" / "uncommon file" prompt on first run. This is expected — the binary is safe, and the checksum above verifies it. Future option: a signed build via the Microsoft Store.

## System requirements

- Windows 10/11 64-bit
- Internet connection required (online shared world)
- A free Ambient City account

## Contact

- Website: https://ambientcity.xyz
