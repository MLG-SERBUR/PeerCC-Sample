# Plan — UWP XMPP client for Windows 10 Mobile

Goal: a UWP XMPP client that runs on Windows 10 Mobile build 15254
(Lumia, sideloaded), built with VS2017 on the user's PC. Voice calls
first, video calls later.

Repo: [MLG-SERBUR/PeerCC-Sample](https://github.com/MLG-SERBUR/PeerCC-Sample)
(fork of `webrtc-uwp/PeerCC-Sample`), branch
`vs2017-w10m-15254-spike`.

Spike runbook (step-by-step build / deploy / call test, do not duplicate
it here): `~/workspace/xmpp-phone-spike/peercc-vs2017/RUNBOOK.md`
(local working copy; also kept alongside this file in the workspace).

## Maintenance rule — read this first

This file is the source of truth for what is done vs pending in this
project. When an item is implemented, verify it by searching the
codebase for the actual code or config (not by asking, not from memory),
then remove it from the pending list or mark it `[x]` with the commit
SHA that did it. Do not leave implemented items pending. Do not mark
anything done that has not been verified in the code, built, or tested
on the device where the item says so.

## 1. PeerCC spike (this repo)

Tests the biggest unknown first: does the `Org.WebRtc` audio/video
path work on Lumia hardware on build 15254? PeerCC-to-PeerCC only.
No XMPP, no Jingle, no VoIP integration in this spike.

Done:

- [x] Fork `webrtc-uwp/PeerCC-Sample` under MLG-SERBUR, branch
  `vs2017-w10m-15254-spike` — commit `75b68fb`
- [x] Patch target/min 10.0.16299.0 to 10.0.15063.0
  (`Client/PeerConnectionClient.WebRtc.csproj`,
  `ClientCore/PeerConnectionClientCore.csproj`) — commit `75b68fb`
- [x] Port to WebRTC 1.71.0.9, step 1: csproj only, Core WebRtc
  1.62.1.1-Beta to 1.71.0.9, NETCore.UWP 5.0.0 and target/min 15063
  kept — commit `d9f478f`. NuGet restore confirmed on his PC
  2026-12-10: restore finished, package in cache with
  `runtimes/win10-arm`, `win10-x86`, `win10-x64`, each
  `Org.webrtc.dll` present. Code still uses the 1.62 API and will
  not compile yet; port steps 2-4 pending below.
- [x] Remove Unity-only PostBuildEvent from ClientCore — commit `75b68fb`
- [x] Patch manifest Min/MaxVersionTested to 10.0.15063.0
  (`Client/Package.WebRtc.appxmanifest`) — commit `75b68fb`

Verification note: the patched files were read back from GitHub after
push (branch at `75b68fb`, files show 15063 and WebRTC 1.71.0.9,
PostBuildEvent count 0). VS2017 build and Lumia test were NOT verified
here — no build or phone run was done in the sandbox.

Pending — only the user can do these, on his PC / Lumia (runbook §3–§5):

- [ ] VS2017 Debug ARM build of `PeerConnectionClient.WebRtc.sln`
  (not ARM64); also build Debug/x86 once for the PC peer
- [x] Port to WebRTC 1.71 API, steps 2-4: Conductor rewritten to
  upstream `webrtc-uwp/PeerCC` m71 version minus Callstats/Unity
  (`WebRtcLib.Setup`, `WebRtcFactory`, `AddTrack`, `OnTrack` /
  `OnRemoveTrack`, hardcoded codec lists, health-stats stub)
  — commit `d65ee29`; SdpUtils m71 version (`SelectCodecs(int, int)`)
  — commit `1a82ec7`; MainViewModel upstream renames
  (`OnAddLocalTrack` / `OnAddRemoteTrack` / `OnRemoveRemoteTrack`,
  static codec/device getters, `RequestAccessForMediaCapture` before
  `Initialize`, audio device enumeration) — commit `fbc28e2`.
  Verified by reading pushed files back from GitHub and grepping for
  old-API / Callstats strings (0 in the WebRtc path; `MediaVideoTrack`
  remains only as an ORTCLIB-guarded alias). NOT build-verified:
  VS2017 Debug ARM/x86 build is the next user action.
- [ ] Deploy to Lumia 15254 (Developer Mode on, USB, VS2017 target
  Device, F5; fallback: Device Portal sideload of ARM Debug .appxbundle)
- [ ] PeerCC call test, go/no-go a–f from runbook §5, via
  `Server/peerconnection_server.exe` on a separate LAN PC, port 8888.
  Server install doc: `Server/README.md` — run instructions and the
  official debug-runtime links if `VCRUNTIME140D.dll` is missing.
  - [x] (a) App launches, no "Failed to obtain access to multimedia
    devices!" dialog — confirmed on Lumia 15254, 2026-12-11: deploys
    and runs, Connect button and available-peers UI visible, no
    buttons tapped yet. Target 19041 / min 15063 package installs
    and launches despite `DispatcherQueue` being absent on 15254;
    `EventQueueMaker.Bind(CoreDispatcher)` path did not throw at
    launch.
  - [x] (b) Camera/mic listed in settings — yes, 2026-12-11
  - [x] (c) Both peers Connect and see each other in the peer list
    — 2026-12-11: phone connects to PC signalling server, PC peer
    connects after loopback exemption
    (`CheckNetIsolation.exe LoopbackExempt -a -n=<PackageFamilyName>`)
  - [ ] (d) Call connects, audio both ways — call connects,
    2026-12-11; audio both ways not yet explicitly confirmed
  - [ ] (e) Video both ways, fps shown — video was being
    transmitted, 2026-12-11; both-ways and fps not yet confirmed.
    Note: something ate all RAM on the PC during the call, process
    unconfirmed, user suspects `peerconnection_server.exe`
  - [ ] (f) Mute / camera toggles, hang-up, second call without restart
- [x] Record the go/no-go result here — **GO, 2026-12-11.** Call
  works, video works, PC peer to Lumia 15254, WebRTC 1.71.0.9 ARM.
  RAM spike on PC during first call, process unconfirmed, possibly
  unrelated; retest with Task Manager sorted by Memory if it recurs.
  Audio both-ways, fps, mute/camera/hang-up/second-call details not
  yet explicitly recorded.

- [x] Release ARM (.NET Native) build/deploy to Lumia — resolved by dropping .NET Native for the spike, see end of this item — first attempt
  2026-12-11 failed in ILC, `NUTC303B`: `IRTCDataChannel.Close()`
  missing implementation on `RTCDataChannel` in generated
  `McgInterop`. Cause, verified in WebRTC 1.71.0.9
  `Org.webrtc.winmd` metadata: `RTCDataChannel` and
  `RTCPeerConnection` are the only two runtime classes implementing
  both an interface with `Close()` (`IRTCDataChannel` /
  `IRTCPeerConnection`) and `Windows.Foundation.IClosable` (also
  `Close()`), with two explicit implementations and no plain
  `Close`. The .NET Native 1.0-era Mcg in NETCore.UWP 5.0.0
  generates a projection missing one implementation; ILC then
  rejects the type while computing compilation roots. Not our code:
  no `DataChannel` reference in Conductor/MainViewModel, and
  narrowing `Default.rd.xml` cannot help because
  `RTCPeerConnection` itself has the same dual-`Close` shape and is
  directly used. Fix attempt pushed 2026-12-11: NETCore.UWP
  5.0.0 -> 5.3.10 in both projects (latest 5.x, .NET Native 1.6 /
  Microsoft.Net.Native.Compiler 1.6.6, still pre-.NET Standard 2.0,
  min stays 15063) — pending user restore + Release ARM rebuild.
  Fallback if 5.3.10 Mcg fails the same way:
  `UseDotNetNativeToolchain=false` for Release (sideload does not
  require .NET Native; only Store submission did).
  Second attempt 2026-12-11 did not test 5.3.10: restore reported
  `NU1605` downgrade 5.3.10 -> 5.0.0, graph showing Client direct
  reference still `>= 5.0.0` while ClientCore was `>= 5.3.10`, and
  ILC path unchanged (`NetNative\15.0.24211`). App project decides
  the .NET Native compiler, so old Mcg ran again and `NUTC303B`
  repeated. Then VS migrated Client from `project.json` to
  PackageReference (`9f94333`, merges `e58fe5c`/`1d8e099`):
  `Client/Backup/project.json` carries 5.3.10 but the migrated
  csproj PackageReference landed at 5.0.0, keeping the downgrade.
  Bump re-applied 2026-12-11 in
  `Client/PeerConnectionClient.WebRtc.csproj` (5.0.0 -> 5.3.10,
  matching ClientCore), stale committed restore artifact
  `Client/PeerConnectionClient.WebRtc.nuget.props` (ProjectJson
  style, local E: paths) deleted and gitignored. Gate unchanged:
  restore with no `NU1605`, then Release ARM rebuild, before the
  5.3.10 verdict counts either way.
  Third attempt 2026-12-11: `NU1605` gone, .NET Native 1.6.6
  compiler actually ran
  (`microsoft.net.native.compiler\1.6.6\tools\Microsoft.NetNative.targets`),
  interop code generated — dual-`Close` `NUTC303B` did not recur.
  New failure later in pipeline, after DispatchProxy proxy
  generation: internal compiler error, `DummyModuleReference`
  cannot cast to `IAssemblyReference`. Known VS2017-era stale
  restore/build-state error, reported after target/min version
  changes; documented remedy is close VS, clear NuGet caches,
  delete `.vs`, `bin`/`obj` (here: `Output\`), restore, rebuild.
  Pending that clean rebuild before any 5.3.10 verdict.
  Same `DummyModuleReference` error reported again 2026-12-11.
  Next hypothesis, from WebRTC 1.71.0.9 package contents: its
  `build/native/webrtc.winuwp.targets` adds the
  `Org.WebRtc.winmd` reference (Implementation `Org.WebRtc.dll`)
  and native-dll copy path only to the project directly
  referencing the package — ClientCore. Client had no direct
  WebRtc reference, only the ClientCore project reference, so
  .NET Native closure in the app project may hold an unresolved
  module reference for `Org.WebRtc`. Fix attempt pushed
  2026-12-11: direct `WebRtc` 1.71.0.9 PackageReference added to
  Client csproj, matching ClientCore. Pending pull + restore +
  Release ARM rebuild; NuGet cache clear remains the queued
  remedy if the error persists unchanged.
  Direct reference did not fix it: same error, same 92 modules,
  2026-12-11. Next queued step is the full documented remedy —
  clear all NuGet caches, close VS, delete `.vs` and `Output\`,
  restore, rebuild — then a detailed-verbosity MSBuild log to
  name the unresolved module if it still persists. Direct WebRtc
  reference in Client stays regardless: app project should
  reference the WinRT component it ships.
  After NuGet cache clear + clean rebuild 2026-12-11, error
  changed: `MCG0004:InternalAssert Assert Failed: field not
  found during [UNKNOWN]`, right after interop generation,
  before serialization. Stale state was part of previous error;
  this is a deeper 1.6.6 Mcg assert, field unnamed in normal
  verbosity. Options: detailed-verbosity log to name the field
  (suspects: HockeySDK.WINRT 4.1.5, `Dynamic="Required All"`
  rooting in Default.rd.xml, target 19041 contracts vs 1.6-era
  compiler), or take the fallback and disable .NET Native for
  Release. Decision pending user.
  Decision 2026-12-11: Debug has .NET Native disabled
  (`UseDotNetNativeToolchain` set only in Release x86/ARM/x64
  property groups), and Debug ARM already deployed to the Lumia
  with call + video working — that deploy stands as the verdict.
  No further Release/.NET Native work for the spike; revisit in
  the real XMPP app. NETCore.UWP 5.3.10 and direct WebRtc
  reference in Client stay.

Fallbacks, in order, if the spike fails:

- [ ] Minimal fresh 15063 UWP app referencing WebRTC 1.71.0.9 directly
  (blank UWP, target 15063 / min 15063 or 10240, same UWP GUID,
  ApplicationDefinition, Windows.WinMD facade if CS0012), calling
  `Org.WebRtc` PeerConnection directly — no PeerCC UI, no HockeyApp,
  no PostBuildEvent, no Unity
- [ ] If that also fails on the phone, the media engine itself is the
  blocker: switch media to PJSIP (pjnath + pjmedia, skip SIP)

## 2. XMPP base decision (after the spike passes)

Do not decide this until the spike result is in. The spike result is
the deciding evidence.

- [x] Spike GO: proceed to XMPP base work below — GO recorded
  2026-12-11, call and video work on Lumia
- [ ] Spike NO-GO: stop, record result, use the fallbacks in §1 first

Options, ranked:

- [x] Hybrid (ranked #1): fork UWPX for chat + build calls as a
  separate native WinRT component around webrtc-uwp. Keeps the only
  working UWP XMPP chat stack; isolates the media engine, which
  cannot live in managed C# at min 15063. **Chosen by user
  2026-12-11.** Fork created: MLG-SERBUR/UWPX-Client, branch
  `w10m-15254` from upstream master `01fd577`, no PR. Downgrade
  scope inventory started 2026-12-11 (projects, packages vs
  min 15063 / NETCore.UWP 5.3.10, EF Core extent, Toolkit/WinUI
  controls, DnsClient, manifest, post-15063 API scan, C#
  language level, OMEMO crypto).
- [ ] Fresh 15063 project reusing only UWPX's `XMPP_API`: cleaner
  min downgrade (dodges the EF Core / Toolkit UI mess), but loses
  UWPX's UI, storage, OMEMO and MUC — all must be rebuilt.
- [ ] Build from scratch: only if the UWPX downgrade proves
  impossible. Base on Waher.Networking.XMPP.UWP (unversioned
  `uap10.0`, actively maintained, IoT-shaped, no Jingle) or SharpXMPP
  (netstandard 1.6, basic client only). Never a bare rewrite.
- [ ] Fork something else: dead end, no credible alternative fork
  exists (Kaidan, Dino, Gajim, Psi, Monal, Siskin, Conversations,
  Movim, Converse.js never targeted Windows Phone / WinRT / UWP).

## 3. UWPX downgrade (if the fork is chosen)

UWPX: [UWPX/UWPX-Client](https://github.com/UWPX/UWPX-Client),
archived Jan 29, 2024, last push Jan 8, 2023, MPL-2.0. Hand-rolled
XMPP stack, MUC / MAM (experimental) / carbons / push / OMEMO
(experimental). No Jingle — Jingle XEP-0166 is in its ToDo list.
Current master min is 18362; PR #101 (Jan 2, 2020) raised min
15063 to 16299 as a toolchain/SDK bump, not a proven API requirement.

Scope inventory done 2026-12-11 (GitHub API + NuGet package
inspection, no clone): 14 projects, all min 18362, target
22000 (UWPX_UI 22621), NETCore.UWP 6.2.14 everywhere.
Ranked steps:

- [ ] 1. Retarget + language pin (S, mechanical): all projects
  target 19041/min 15063, NETCore.UWP 5.3.10, LangVersion 7.3;
  rewrite `is not null` x110 (52 files) and target-typed `new()`
  x2 for VS2017/C# 7.3; manifest TargetDeviceFamily Min/Max
  15063 (currently placeholder 10.0.0.0), add `microphone`
  capability (missing, needed for calls)
- [ ] 2. Removals (S-M): AppCenter family 4.5.3 (dep floor
  NETCore 6.2.8, service retired, ~14 files, stub helpers);
  Microsoft.Bcl.AsyncInterfaces (1 use, `IAsyncDisposable` in
  Manager); EF Core Tools; exclude Component_Tests and
  XMPP_API_IoT from phone build
- [ ] 3. Package downgrades (M-L, compile-error-driven):
  Toolkit family 7.1.2 to 4.0.0 (verified `lib/uap10.0`);
  remove Toolkit.Uwp.UI.Behaviors (no old version, 1 use
  FadeHeaderBehavior) and Toolkit.Uwp.UI.Media (no old version,
  AttachedCardShadow x22, toolkit AcrylicBrush x8,
  BackdropBlurBrush x1 — replace); Portable.BouncyCastle
  1.9.0 to 1.8.5 (netstandard1.3); sqlite-net-pcl 1.8.116 to
  1.6.292 (1.7+ netstandard2.0-only; 1.6.292 has uap10.0 native
  e_sqlite3); DnsClient 1.6.1 to 1.4.0 (same netstandard1.3
  asset, drops Microsoft.Win32.Registry dep; single SRV site
  in TcpConnection.cs). Keep: WinUI 2.7.0 (plain `lib/uap10.0`
  asset, runtime on 15254 unproven — NavigationView x20,
  Expander, InfoBadge, AnimatedVisualPlayer, Lottie),
  Toolkit.Uwp.Notifications 7.1.2 (ships uap10.0.10240 asset),
  NLog, Newtonsoft.Json, ZXing.Net, QRCoder (netstandard1.3
  assets). Risk spots: MarkdownTextBlock x33, Loading x8,
  ImageEx x5, ListDetailsView x4, Effects.Shadow x46, Implicit
  animations x42
- [ ] 4. OMEMO crypto swap (M): Easy-X25519 1.0.0 is
  netstandard2.0-only, 2 call sites — replace with BouncyCastle
  1.8.5 X25519. Same work item as #172: code feeds X25519
  private key straight into Ed25519.Sign, verifies against
  X25519 public key, no XEdDSA conversion anywhere. Fix =
  proper XEdDSA. Test vectors in Component_Tests
- [ ] 5. EF Core 3.1.27 to sqlite-net-pcl rewrite (L, biggest
  chunk): MainDbContext 29 DbSets, 106 references / 51 files,
  34 model files, [NotMapped] x175, Include-graph eager loading
  via EF metadata (GetIncludePaths, 17 Include sites), change
  tracking, LINQ-to-EF. No EF migrations (EnsureCreated + one
  hand-rolled SQL migration). Landing pad exists:
  Shared TSSQLiteConnection wraps sqlite-net. Fresh DB on phone
  acceptable, no data migration
- [ ] 6. Post-15063 API pass (M, runtime-driven): guards sparse
  (10 ApiInformation uses). Unguarded candidates compile at
  target 19041, fail at runtime on 15254: KeyboardAccelerator
  (16299), platform AcrylicBrush/RevealBrush (16299),
  WinUI BackdropMaterial, StoreContext (IAP), Composition
  surface. Guard or remove; verify WinUI 2.7 controls on device
- [ ] 7. VS2017 Debug ARM build installs and runs on Lumia
  15254; chat (login, roster, 1:1, MUC) works — milestone 1.
  Debug first; Release has UseDotNetNativeToolchain=true in
  UWPX_UI + Component_Tests, expect Mcg trouble like PeerCC.
  Unknowns only build/device settles: WinUI 2.7 runtime,
  Toolkit 4.0 API deltas, Notifications 10240 asset completeness,
  BouncyCastle 1.8.5 API, sqlite native ARM load, DnsClient SRV
  on phone stack, WNS push + timer background task on 15254

### Alternative compared 2026-12-11: revert to old UWPX base

Verdict: old base wins, not close. Base on `v.0.22.0.0`
(`ff75d6c`, 2019-12-21, "Goodbye Windows Mobile"), not v0.21.1:
v0.22 still min 15063/target 17763, same packages as v0.21.1,
plus MUC members list, direct invitations, XEP-0336. Actual
raise was PR #101 `1a472fe` 2019-12-22 (min 15063 to 16299),
merged 2020-01-02. Nothing after v0.22 installs on 15254.

Old base state: VS2017-era solution (Format 12, VS15), 13
projects, all target 17763/min 15063, ARM config, CI built
x86|x64|ARM on vs2017-win2016. Toolkit uniformly 4.0.0 (the
version master-downgrade targets), WinUI 2.1, storage
sqlite-net-pcl 1.6.292 direct (20 models, 8 DB managers, zero
EF Core), OMEMO via signal-protocol-pcl 2.2.0 (axolotl era,
XEdDSA correct for its era), zero post-C#7.3 syntax in 768
files. NETCore.UWP 6.2.9 as shipped — keep-as-shipped vs pin
5.3.10 is a build-test decision (2 nuspec floors bite only if
pinning: Toolkit Notifications 4.0.0, ColorCode.UWP).
Dead weight: legacy `UWP XMPP Client` UI (219 files, sole
Telerik consumer), Component_Tests, XMPP_API_IoT, AppCenter
2.5.0 (strip, hardcoded secret), in-tree C++ AES_GCM project
(replace with WinRT AesGcm, deletes only native project).
WindowsMobile extension SDK refs in 4 projects, actual
Windows.Phone use tiny. Manifest: no microphone (add), no
push/background extension.

Present at old base: MUC, carbons, chat states, receipts,
bookmarks, disco, axolotl OMEMO 1:1, image receiving, spam
filter. Absent, landed later: MAM (v0.30, 2021-01), real WNS
push XEP-0357 (stable v0.35.1, needs author's push server +
WNS identity — service-blocked on either base), OMEMO
0.7/0.8 (v0.31/v0.38, incompatible with axolotl and modern
clients), avatars XEP-0084 (v0.39), provider list (v0.33),
quotes (v0.37), typing indicator (v0.34), incremental history
(v0.28). Absent at both: in-band registration, blocking, CSI,
caps, voice messages, usable HTTP upload, stream management
(hard-disabled both). Bugs: #172 and #166 are master-only
regressions; #34 both.

Forward-port feasibility: entanglement cliff is EF rewrite
(2020-12-28, v0.31), second cliff Toolkit 7 (2021-08-28).
2020 work built on old architecture: MAM portable from
v0.29/v0.30 (Data_Manager2 pattern + XEP-0359), 2020
connection/disco/MUC fixes cherry-pickable, OMEMO 0.8 library
contained behind IOmemoStorage (storage adapter + BouncyCastle
1.8.5 + Easy-X25519 replacement + XEdDSA fix = same crypto
work as master step 4, minus EF), avatars medium,
providers/quotes/typing small. Never portable: Toolkit >=5
UI, WinUI 2.7/Mica.

Old-base security: STARTTLS TLS1.2 pinned, fine vs modern
servers; SASL SCRAM-SHA-256 broken (name only, proof still
SHA1 — preferred mechanism fails vs real SHA-256 servers,
small fix or demote); cert hostname overwritten by SRV target
(hosted domains may need InvalidName whitelist).

Effort: first Lumia deploy A = steps 1-3 + EF rewrite (L)
before app compiles, WinUI 2.7 runtime unknown. B = strip
dead projects/AppCenter, NETCore decision, AES_GCM replace,
SCRAM fix (S-M, tree built for this phone). Parity: A by
construction minus downgrade breakage, #166/#172 remain;
B ports MAM/OMEMO/avatars/etc, ends ahead on #166/#172.
Master's only advantage is UI polish that does not survive
15063 anyway.

- [x] Decision: **B chosen by user 2026-12-11.** Branch
  `v022-w10m-15254` created in MLG-SERBUR/UWPX-Client at
  `ff75d6c`, no PR. Master-downgrade branch `w10m-15254` kept
  untouched as reference. Milestone-1 prep started: strip dead
  projects (legacy UI, Component_Tests, XMPP_API_IoT,
  BackgroundSocket, Push_App_Server) + AppCenter, replace C++
  AES_GCM with WinRT AesGcm, fix SCRAM-SHA-256, manifest
  Min/Max 15063 + microphone, retarget 19041/min 15063,
  LangVersion 7.3, NETCore.UWP 6.2.9 kept as-shipped for first
  build test (pin 5.3.10 is fallback). Then user VS2017 Debug
  ARM build/deploy, login/roster/1:1/MUC on Lumia. Forward
  ports after milestone 1, in order: 2020 connection/disco
  fixes, MAM + XEP-0359 (from v0.29/v0.30), OMEMO 0.8 library
  + BouncyCastle 1.8.5 + XEdDSA fix, avatars/quotes/providers.
  Milestone-1 prep done 2026-12-11, branch head `7c8bf60`,
  7 commits, no PR, read-back/grep verified only (no sandbox
  build): `416b561` dead projects deleted (269 files incl IoT
  UI rip in remaining projects, ZXing direct ref added),
  `3836705` AppCenter removed (secret gone, settings toggles
  remain inert), `c44b8de` AES_GCM C++ to WinRT AesGcm (callers
  untouched, no C++ workload), `391b716` SCRAM-SHA-256 fixed
  (RFC 7677 vector verified, PLAIN refused without TLS),
  `e2984eb` manifest 15063 + microphone, `4cf33e1` retarget
  19041/min 15063 + LangVersion 7.3 + WindowsMobile SDK refs
  removed (VibratePress stubbed no-op), `7c8bf60` docs cleanup.
  7 projects remain, all NETCore.UWP 6.2.9 as-shipped.
  DnsClient 1.2.0/NLog 4.6.8 kept (netstandard1.3 assets,
  restore confirms). Pre-existing missing items: seguiemj/
  segmdl2 fonts, UWPX_UI_StoreKey.pfx; TemporaryKey.pfx may be
  expired. Awaiting user VS2017 restore + Debug ARM deploy.
  CI added 2026-12-11: `.github/workflows/build.yml` on
  v022 branch, windows-2022/VS2022, restore + Debug ARM build
  (target SDK 22621 override initially; since 2026-12-12 CI
  installs SDK 19041 and builds target 19041/min 15063, green
  run 48990999385 — target 15063 rejected: post-15063 APIs
  behind ApiInformation guards need newer contracts to
  compile, min governs install), self-signed sideload signing
  matching manifest
  publisher, appx+cer+dependencies artifact. Green run
  48866432420 after fixing: Pack target global-property leak,
  setupFont PreBuildEvent $(SolutionDir) to
  $(MSBuildProjectDirectory), Buffer ambiguity in SCRAM code,
  StatusBar via reflection (no WindowsMobile extension SDK),
  ManageBookmarks button/handler removed (page was legacy-UI
  only; port bookmarks UI from master later), AppCenter Push
  call removed. 0 errors, 4 warnings. NETCore.UWP 6.2.9
  restore/build proven in CI. Awaiting Lumia install/runtime
  test (Device Portal with artifact, or VS2017 deploy).
  Local VS2017 Debug ARM build 2026-12-12: 6 projects built,
  UWPX_UI compiled to exe, appx packaging failed APPX0108
  expired TemporaryKey certificate. Own certificate needed
  (Packaging tab Choose Certificate Create, publisher must
  match manifest Publisher or update manifest to own CN).
  2026-12-12: deployed to Lumia, runs to add-account screen.
  WinUI 2.1/sqlite/StatusBar runtime on 15254 proven to that
  point. Login/roster/1:1/MUC untested: no XMPP server yet.

## 4. Known fixes in the UWPX fork

- [ ] OMEMO #172: identity key signing does not match the spec.
  UWPX signs with EdDSA over Curve25519 keys instead of XEdDSA over
  Ed25519. Convert Curve25519 to Ed25519 before signing
  (`KeyHelper.SignPreKey`); republish bundles; verify interop
  against Conversations / Kaidan. Draft fix PR #173 was never merged.
- [ ] MUC #34: changing the MUC subject disconnects the account
- [ ] #166: ListDetailsView loses selection on reorder (may vanish
  if the UI is rewritten or the Toolkit is downgraded)

## 5. Calls — Jingle over XMPP, driving Org.WebRtc

XMPP carries signalling only. Media is RTP / DTLS-SRTP. There is no
maintained .NET Jingle library usable on the phone; write this layer.

- [ ] Jingle signalling (XEP-0166 session, XEP-0167 RTP sessions,
  XEP-0176 ICE-UDP, XEP-0293 RTP feedback) over the XMPP stack,
  driving the `Org.WebRtc` peer connection
- [ ] SDP ↔ Jingle mapping (reference logic: strophe.jingle /
  sdp-jingle-json, MIT — JS, needs a C# port, not a drop-in)
- [ ] Jingle Message Initiation, XEP-0353: `propose` to the bare JID
  with exactly the media the following `session-initiate` will
  carry, then `ringing` / `proceed` / `reject` / `retract` / `finish`
- [ ] DTLS required — a call without DTLS is rejected by
  Conversations
- [ ] XEP-0215 External Service Discovery: STUN/TURN servers and
  short-lived TURN credentials from the server
- [ ] TURN server hosted (coturn or ejabberd / Prosody with
  XEP-0215); peer-to-peer calls fail across most NATs without TURN
- [ ] Conversations interop checklist — advertise all of:
  `urn:xmpp:jingle:1`, `urn:xmpp:jingle:transports:ice-udp:1`,
  `urn:xmpp:jingle:apps:rtp:1`, `urn:xmpp:jingle:apps:dtls:0`,
  `urn:xmpp:jingle:apps:rtp:audio`
- [ ] First audio call to Conversations through the server's TURN
- [ ] VoipCallCoordinator with `ApiInformation` guards
  (`SetupNewAcceptedCall` was backported to Mobile build 15235, so
  it is present on 15254; `ReserveCallResourcesAsync` arrived in
  1809 and is NOT available on the phone — use the old two-process
  model, not single-process)
- [ ] Background VoIP wake-up must be tested on 15254 — do not
  assume it works; UWPX push relies on a WNS background task,
  confirm it still wakes the phone before relying on it for
  incoming calls

## 6. Video later

- [ ] Second `content` / track in the same Jingle session (video
  is not a new call)
- [ ] Camera capture, codec negotiation (VP8 / VP9 / H.264),
  video UI, bandwidth handling

## 7. Toolchain constraints

- [ ] VS2017 on his PC — do not install extra components or
  workloads to make the project work; adapt the project to his
  existing setup
- [ ] Windows 10 SDK target 10.0.19041.0, min 10.0.15063.0
  (target raised 2026-12-11, commits `cf104d1`/`36ea604`: Org.WebRtc
  1.71 `EventQueueMaker.Bind` overload references `DispatcherQueue`,
  absent from the 15063 contract, CS7069 at target 15063. Min stays
  15063 so it still installs on 15254; runtime on Lumia unproven.
  `VideoCapturer.Create` in the NuGet winmd takes a
  `VideoCapturerCreationParameters` object, not 3 args, fixed in
  `8c9f7e1`.)
  (VS2022 cannot target 15063 as a UWP target; SDK 26100 and later
  dropped ARM32 system libraries, so build with SDK 22621 or older
  if VS2022 is ever used; VS2022 17.14 removed ARM32 .NET
  debugging — pin 17.12 LTSC or deploy without the debugger)
- [ ] ARM, not ARM64 — WebRTC 1.71.0.9 has no ARM64; Lumia is ARM32
- [ ] Libraries at netstandard 1.4 or lower — netstandard 2.0 needs
  min 16299 and is blocked on 15254 (Microsoft: UWP apps do not
  support .NET Standard 2.0 on Windows 10 Mobile)
- [ ] Sideload only — assume the Store no longer accepts new
  Windows 10 Mobile submissions; deploy via Developer Mode /
  Device Portal / `Add-AppxPackage`

## 8. Dead ends — do not pursue

- [ ] Any netstandard 2.0 package as a reference at min 15063
  (XmppDotNet, SIPSorcery, NSec, EF Core 3.1, NETCore.UWP 6.x,
  Toolkit 6+/7.x) — downgrade or replace, never force it
- [ ] Min 16299 or higher — the app will not install on 15254
- [ ] WinUI 2.8+ / Toolkit 7.x at min 15063
- [ ] ARM64 builds for the phone
- [ ] Hand-rolled RTP / ICE / DTLS — use webrtc-uwp (or PJSIP as
  fallback); re-implementing WebRTC is out of scope
- [ ] Jabber-Net / agsXMPP / Sharp.Xmpp (olibos) — .NET Framework
  only, no UWP target
- [ ] WebView / JS client for calls on the phone — no WebView2 on
  Windows 10 Mobile; Linphone UWP is x64-only
- [ ] Waiting for a maintained .NET Jingle library — none exists;
  budget to write the Jingle layer
