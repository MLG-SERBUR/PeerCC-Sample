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
seven returned HTTP 200 at that time; exact URLs may expire as
superseded versions rotate — see the discovery path below to
re-find them).

**Use the x86 set.** `peerconnection_server.exe` is 32-bit. Using
x64 DLLs with it gives "The application was unable to start
correctly (0xc000007b)" — bitness mismatch. The x64 links are
listed only so a future reader does not grab them by mistake.

### x86 — use this one

- VC debug runtime — use the *second* RuntimeDebug variant (its cab
  holds `*_x86` files; the first variant cab holds `*_amd64`):
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/be79fb868dae02f4bb1789b89d238bc18d154edd9dd5f0e21b24d962ed80c508/vc_RuntimeDebug.msi
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/1cfc2a3ab42ffa3bc1e49593decd03f0c0a7c7423dd663a0ab695fe683c86fc5/cab1.cab
- UCRT debug (`ucrtbased.dll`) — Win11 SDK 22621 "Universal CRT
  Tools x86":
  - https://download.visualstudio.microsoft.com/download/pr/10d3c2ab-450a-44f7-84b4-a11b2bade847/5e710e60ae009905e62bdd0b87e8b895/universal%20crt%20tools%20x86-x86_en-us.msi
  - https://download.visualstudio.microsoft.com/download/pr/10d3c2ab-450a-44f7-84b4-a11b2bade847/2241b3e43b8853412a858610ce3f4c28/e10f8811d44b50885777f56f8272f66b.cab

### x64 — do NOT use with this exe

- VC debug runtime (`vc_RuntimeDebug.msi` + `cab1.cab`, contains
  `vcruntime140d.dll` etc. — its cab holds `*_amd64` files):
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/4fd8cbe4ab8f1dc9b26f0e531ab0355780dc40ca0fd4f514e22de730c377ca38/vc_RuntimeDebug.msi
  - https://download.visualstudio.microsoft.com/download/pr/45d3b8dd-bced-4b37-9974-142f748d710c/25e3a560327797998ac10357ed5ed41d5b638d36a9b092d2004fb912da027a43/cab1.cab
- UCRT debug (`ucrtbased.dll`):
  - https://download.visualstudio.microsoft.com/download/pr/10d3c2ab-450a-44f7-84b4-a11b2bade847/43fe1b6f4a483c6adb34297f897a6199/05254f60ea43b4e3959b17cdb03268c0.cab

## Extract

MSIs are stubs (metadata only, incl. the File table that maps cab
stream names); only the cabs carry DLLs. Cab stream names are
MSI-sanitized, hence the rename step. `msiinfo export <msi> File`
shows the mapping. Put the resulting DLLs beside
`peerconnection_server.exe`.

Windows (7-Zip): extract each cab, take the `*_x86` files (skip
`libomp*`), rename by stripping `_x86`, copy the UCRT cab entry
`fil9fe71b2b54d696e78fc94b50d38e2ab9` to `ucrtbased.dll`, put all
DLLs beside the exe.

Linux (bash, same steps):

```bash
mkdir dlls && cd dlls
curl -sSLO <vc-cab-url> && curl -sSLO <ucrt-cab-url>
7z x -o vc  <vc-cab-file>          # names like vcruntime140d.dll_x86
7z x -o ucrt <ucrt-cab-file>       # entry fil9fe71b2b54d696e78fc94b50d38e2ab9
for f in vc/*_x86; do b=$(basename "$f"); case "$b" in libomp*) continue;; esac; cp "$f" "${b%_x86}"; done
cp ucrt/fil9fe71b2b54d696e78fc94b50d38e2ab9 ucrtbased.dll
```

Copy the resulting `*.dll` next to `peerconnection_server.exe`.

For the x64 set only (do not use with this exe): extract the cab,
rename `<dll>_amd64` → `<dll>`. UCRT cab entry
`fila32b2692a1c0a67b5fbf0d4fe6db1bcb` → `ucrtbased.dll` (name from
the MSI File table).

Notes: URLs are versioned/hashed; they rotate over time. Same
content is also reachable by downloading a layout via
`vs_BuildTools.exe --layout` on Windows. Debug CRT is not
redistributable — local development use only.

Stable discovery path (re-find current URLs when the ones above
expire): `https://aka.ms/vs/17/release/channel` →
`VisualStudio.vsman` URL inside channel.json → grep packages
`Microsoft.VisualCpp.RuntimeDebug.14` and `Win11SDK_10.0.22621`
for payload URLs.
