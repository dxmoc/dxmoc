<a href="https://github.com/dxmoc">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="dxmoc: small tools that do one thing, need nothing and keep working" src="assets/header-light.svg" width="100%">
  </picture>
</a>

I build small, self-contained tools for problems I actually have. If something
needs a package manager just to start, I usually keep rewriting it until it
does not.

## Things I made

| | What it does | Built with |
| --- | --- | --- |
| [**ventoy-iso-updater**](https://github.com/dxmoc/ventoy-iso-updater) <br> ![release](https://img.shields.io/github/v/release/dxmoc/ventoy-iso-updater?style=flat-square&label=&color=2ea043) | Keeps every ISO on a Ventoy stick current. Finds new versions on its own, downloads only what changed and removes what it replaced. One binary for Windows, Linux, macOS, WSL. | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust&theme=light"><img src="https://skillicons.dev/icons?i=rust" height="32" alt="Rust"></picture><br><sub>single binary, no runtime</sub> |
| [**sc-outfitter**](https://github.com/dxmoc/sc-outfitter) <br> ![release](https://img.shields.io/github/v/release/dxmoc/sc-outfitter?style=flat-square&label=&color=2ea043) | The best loadout you can actually buy for a Star Citizen ship, plus the shopping route through Stanton, Pyro and Nyx. Also plans the trip for an erkul.games build. | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&theme=light"><img src="https://skillicons.dev/icons?i=cs,dotnet" height="32" alt="C#, .NET"></picture><br><sub>WPF, no NuGet packages</sub> |
| [**LiquidFin**](https://github.com/dxmoc/jellyfin-liquidfin-theme) <br> ![release](https://img.shields.io/github/v/release/dxmoc/jellyfin-liquidfin-theme?style=flat-square&label=&color=2ea043) | Liquid Glass for Jellyfin: translucent panes, refracted edges, capsule controls. One stylesheet, no JavaScript, no external requests. | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=css&theme=light"><img src="https://skillicons.dev/icons?i=css" height="32" alt="CSS"></picture><br><sub>one stylesheet</sub> |
| [**aniworld-cli**](https://github.com/dxmoc/aniworld-cli) <br> ![release](https://img.shields.io/github/v/release/dxmoc/aniworld-cli?style=flat-square&label=&color=2ea043) | Lean terminal client for aniworld.to. Search, pick, watch in mpv. Streaming only, German interface. | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py&theme=light"><img src="https://skillicons.dev/icons?i=py" height="32" alt="Python"></picture><br><sub>mpv for playback</sub> |

## Toolbox

<picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust,py,cs,dotnet,css,githubactions,git&theme=light"><img src="https://skillicons.dev/icons?i=rust,py,cs,dotnet,css,githubactions,git" height="40" alt="Rust, Python, C#, .NET, CSS, GitHub Actions, Git"></picture>

## House rules

<table>
<tr>
<td width="50%" valign="top">

**Nothing to install.** The standard library is enough more often than people think.

**One file beats a framework.** A theme is a stylesheet, a tool is a script.

**No phoning home.** No accounts, no telemetry, no requests nobody asked for.

</td>
<td width="50%" valign="top">

**Say what is untested.** A README that names its gaps beats one that hides them.

**Boring beats clever.** It should still run next year without me touching it.

**Clean up after yourself.** Replace the old version, do not pile up new ones.

</td>
</tr>
</table>

## Lately

<table>
<tr>
<td width="50%" valign="top">

**Releases**

<!-- releases:start -->
[aniworld-cli v0.5.0](https://github.com/dxmoc/aniworld-cli/releases/tag/v0.5.0) <sub>2026-12-09</sub>

[ventoy-iso-updater v1.1.5](https://github.com/dxmoc/ventoy-iso-updater/releases/tag/v1.1.5) <sub>2026-12-02</sub>

[sc-outfitter v1.3.4](https://github.com/dxmoc/sc-outfitter/releases/tag/v1.3.4) <sub>2026-12-02</sub>

[jellyfin-liquidfin-theme v0.2.6](https://github.com/dxmoc/jellyfin-liquidfin-theme/releases/tag/v0.2.6) <sub>2026-11-15</sub>
<!-- releases:end -->

</td>
<td width="50%" valign="top">

**Elsewhere on GitHub**

<!-- elsewhere:start -->
[anthropics/claude-code#18435](https://github.com/anthropics/claude-code/issues/18435) issue: (FEATURE) Add the ability to manage multiple Claude accounts within the Claude Desktop app with easy switching between profiles. <sub>2026-12-22</sub>

[anmolkapil/plexo#216](https://github.com/anmolkapil/plexo/issues/216) issue: Support for FPT/SFTP <sub>2026-12-18</sub>

[brave/brave-browser#62180](https://github.com/brave/brave-browser/issues/62180) issue: (iOS) Page rests about 60 px scrolled down after pull-to-refresh <sub>2026-12-17</sub>

[anthropics/claude-code#110219](https://github.com/anthropics/claude-code/issues/110219) issue: Render plugin UI (bands, status line) in Remote Control sessions on claude.ai/code and the mobile app <sub>2026-12-14</sub>

[FilenCloudDienste/filen-ts#187](https://github.com/FilenCloudDienste/filen-ts/issues/187) issue: "Biometrics are not available on this device" on cold start, Face ID works after resume <sub>2026-12-14</sub>
<!-- elsewhere:end -->

</td>
</tr>
</table>

## Get in touch

Questions about one of my projects, an idea, or something that does not fit
into an issue: mail me at **[mail@corvyn.org](mailto:mail@corvyn.org)**. My
inbox is always open.

Encrypted mail is welcome. Fingerprint
`3F3F EB4D 9CED 560F 4E44  F407 0353 506E 0CC7 2C99`, key as
[`publickey.asc`](publickey.asc) or right here:

<details>
<summary>PGP public key</summary>

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

xjMEanmRLxYJKwYBBAHaRw8BAQdAX+/T/3gVISmaUX1/c/iIsX+Ff/FsdqsE
vyfWrxT5J4TNIW1haWxAY29ydnluLm9yZyA8bWFpbEBjb3J2eW4ub3JnPsLA
EQQTFgoAgwWCanmRLwMLCQcJEANTUG4MxyyZRRQAAAAAABwAIHNhbHRAbm90
YXRpb25zLm9wZW5wZ3Bqcy5vcmcPajuMPQrtxDdDbdzoe0My/fbqkV5dMpia
m54I4J6cWgMVCggEFgACAQIZAQKbAwIeARYhBD8/602c7VYPTkT0BwNTUG4M
xyyZAACpogEA//AKy8mQjDtccvOl3agtzikSh8MF6ML3mdy68UZa4IsBAMBY
7jhIAhIzR2nLtymCT0gZz873YOIWaYWPyFv4IXsEzjgEanmRLxIKKwYBBAGX
VQEFAQEHQP2v1uwYw3NA9RX+Zreepp3ZxJX/WUlLT8LHWGQSsQxxAwEIB8K+
BBgWCgBwBYJqeZEvCRADU1BuDMcsmUUUAAAAAAAcACBzYWx0QG5vdGF0aW9u
cy5vcGVucGdwanMub3Jn6caBZSuvgS+Zc8vdEDjo15iQBOQbURqpTNdL6GO2
mwECmwwWIQQ/P+tNnO1WD05E9AcDU1BuDMcsmQAAwJkBAPH2zsMtXCt8r0N3
4rNfDoNCWBBalYLjU0aUurMyq9OeAQDzIWIqwydALsptm+PBmDF8KXwrGl2w
zN0DC7GazTXlBw==
=em3m
-----END PGP PUBLIC KEY BLOCK-----
```

</details>

<sub>The header is drawn by <code>scripts/make_header.py</code>, the lists above refresh themselves once a day. Both use nothing but the Python standard library, of course.</sub>

<p align="right"><i>See you Space Cowboy!</i></p>
