# PeerCC signalling server

`peerconnection_server.exe` is the precompiled upstream signalling
server from `webrtc-uwp/PeerCC-Sample`. No source for it in this repo
— `Server/` only has the exe.

## Run it

Run it on a separate PC on the same LAN as both peers, port 8888:

```
Server\peerconnection_server.exe
```

Note that PC's LAN IP. In each peer, tap the gear icon, enter that
IP + port `8888`, tap Connect. No STUN/TURN for this first test —
same LAN only. Leave the console open; it logs client activity.

## `VCRUNTIME140D.dll` missing

The exe is a Debug build (32-bit), so it needs the debug CRT
(`vcruntime140d.dll`, etc.). The VC++ Redist does NOT contain debug
DLLs, and random DLL-download sites are not a source.

Official source is the Visual Studio debug runtime payloads on
`download.visualstudio.microsoft.com`. Verified 2026-12-09 (all
three returned HTTP 200 at that time; exact URLs may expire as
superseded versions rotate — see the discovery path below to
re-find them):

- VC debug runtime (`vc_RuntimeDebug.msi` + `cab1.cab`, contains
  `vcruntime140d.dll` etc.):
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/4fd8cbe4ab8f1dc9b26f0e531ab0355780dc40ca0fd4f514e22de730c377ca38/vc_RuntimeDebug.msi
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/25e3a560327797998ac10357ed5ed41d5b638d36a9b092d2004fb912da027a43/cab1.cab
- UCRT debug (`ucrtbased.dll`):
  - https://download.visualstudio.microsoft.com/download/pr/10d3c2ab-450a-44f7-84b4-a11b2bade847/43fe1b6f4a483c6adb34297f897a6199/05254f60ea43b4e3959b17cdb03268c0.cab

Extract: `7z x vc_RuntimeDebug.msi` is a stub — the payload is
`cab1.cab`; extract the cab, rename `<dll>_amd64` → `<dll>`. UCRT
cab entry `fila32b2692a1c0a67b5fbf0d4fe6db1bcb` → `ucrtbased.dll`
(name from the MSI File table). Put the DLLs beside
`peerconnection_server.exe`. The exe is 32-bit, so use the x86
debug CRT files.

Stable discovery path (re-find current URLs when the ones above
expire): `https://aka.ms/vs/17/release/channel` →
`VisualStudio.vsman` URL inside channel.json → grep packages
`Microsoft.VisualCpp.RuntimeDebug.14` and `Win11SDK_10.0.22621`
for payload URLs.
