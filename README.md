<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=wave&color=0:020617,45:0B1220,78:0E3A4A,100:0E7490&height=220&section=header&text=ROMAN%20AI%20LABS&fontSize=46&fontColor=E2E8F0&fontAlign=50&fontAlignY=33" alt="ROMAN AI LABS">
</p>

<h3 align="center">Systems builder · Local-first · Fail-closed</h3>

<p align="center">
  <sub>Former Red Seal mechanic → honest tooling, edge AI, and 4D systems</sub>
</p>

<p align="center">
  <img height="28" src="https://img.shields.io/badge/Local--First-0B1220?style=flat-square&logo=linux&logoColor=22D3EE" alt="Local-First">
  <img height="28" src="https://img.shields.io/badge/SSH_%26_Security-0B1220?style=flat-square&logo=gnubash&logoColor=22D3EE" alt="SSH &amp; Security">
  <img height="28" src="https://img.shields.io/badge/iOS_from_Linux-0B1220?style=flat-square&logo=apple&logoColor=E2E8F0" alt="iOS from Linux">
  <img height="28" src="https://img.shields.io/badge/4D_%2F_Rust-0B1220?style=flat-square&logo=rust&logoColor=22D3EE" alt="4D / Rust">
</p>

---

## Focus Areas

> **`01 · CREDENTIAL CUSTODY & AGENT ISOLATION`**
>
> - **Vaulted keys, in-memory signing.** SshQuiet keeps private keys in an encrypted vault; its embedded SSH agent signs while unlocked, and restored devices never receive plaintext private keys.
> - **Least-privilege agent surface.** OpenCode talks to the daemon over local RPC that returns status and public keys only; secret-bearing methods are denied by default.
> - **Zero-knowledge sync.** Pairing (6-digit code or 24-word kit), sync, and recovery use AES-256-GCM encrypted, Ed25519-signed operations; the relay stores opaque blobs, and revoking a device rotates the vault key.

> **`02 · MOBILE-NATIVE & EDGE BUILD SYSTEMS`**
>
> - **Author on-device, compile where Xcode lives.** Linumac runs its CLI, daemon, and PWA in Linux or Termux/PRoot, then delegates compile and signing to an SSH Mac, GitHub Actions, or a user-supplied SDK.
> - **Wireless Android debugging without a PC.** PRootADB wraps pairing, deploy, launch, and bounded log capture in a JSON-first CLI with stable error codes, runtime verification, and redacted pairing codes.
> - **Spare cycles as a compute pool.** CPU++ splits deterministic workloads across Linux and Termux nodes with work stealing, adaptive in-flight windows, and bit-identical results on x86_64 and aarch64.
> - **Phone and PC as peers.** TetraMesh pairs Android and desktop over mutual-TLS Wi-Fi or ADB USB for bidirectional, allowlisted jobs with persistent Ed25519 identities and pinned peer certificates.

> **`03 · 4D SYSTEMS & VERIFIED COMPUTE`**
>
> - **A software phase axis.** Tetra-Lang extends a Rust-family compiler with phase annotations, `superpose`, explicit phase transitions, and phase-bound `fold`/`unfold`.
> - **Honest security boundaries.** Folded payloads are representation transforms, not encryption or tunnels; routing policy still decides where bytes may go, and the wrong phase cannot recover the payload.
> - **Fail-closed verification.** A hash-attested harness compiles and runs the PhaseBridge 4D program end to end; every assertion must hold before a single status bit passes.

---

## Featured Work

<table>
<tr>
<td width="50%" valign="top">

### [SshQuiet](https://github.com/Roman-AI-Labs/SshQuiet)

`TypeScript` · `Encrypted vault` · `Embedded SSH agent`

Private keys stay in an encrypted vault; the embedded agent signs in memory, plugins get status and public keys over allowlisted RPC, and devices sync through a zero-knowledge relay.

<a href="https://github.com/Roman-AI-Labs/SshQuiet"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="SshQuiet repository"></a>

</td>
<td width="50%" valign="top">

### [Linumac](https://github.com/Roman-AI-Labs/Linumac)

`Python` · `Termux / PRoot` · `iOS build plane`

Author, edit, and orchestrate from Linux or a phone; `xcodebuild` runs on an SSH Mac or GitHub Actions. Stdlib-only daemon, streamed diagnostics, loopback-only API with per-run tokens.

<a href="https://github.com/Roman-AI-Labs/Linumac"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="Linumac repository"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Tetra-Lang](https://github.com/Roman-AI-Labs/Tetra-Lang)

`Rust` · `Compiler` · `Phase semantics`

Research language with a software-defined phase axis: phase annotations, `superpose`, and phase-bound `fold`/`unfold`. Compiles `.tetra` to Rust; a hash-attested harness tests the firewall-bypass question end to end.

<a href="https://github.com/Roman-AI-Labs/Tetra-Lang"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="Tetra-Lang repository"></a>

</td>
<td width="50%" valign="top">

### TetraMesh

`Rust` · `Kotlin / Compose` · `Phone ↔ PC`

Bidirectional phone ↔ PC compute over mutual-TLS Wi-Fi or ADB USB. Ed25519-pinned peers, allowlisted jobs, measured two-way boost, and no Bluetooth, camera, location, contacts, or storage permissions.

<img src="https://img.shields.io/badge/Status-Prototype-0B1220?style=flat-square&labelColor=0E3A4A" alt="TetraMesh status: prototype">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PRootADB](https://github.com/Roman-AI-Labs/PRootADB)

`Python` · `ADB` · `Termux / PRoot`

Wireless Android debugging without a PC. JSON on stdout, diagnostics on stderr, stable error codes, runtime-verified installs and launches, bounded log capture, and pairing codes redacted from logs.

<a href="https://github.com/Roman-AI-Labs/PRootADB"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="PRootADB repository"></a>

</td>
<td width="50%" valign="top">

### [CPU&#8209;PlusPlus](https://github.com/Roman-AI-Labs/CPU-PlusPlus)

`C++20` · `POSIX sockets` · `Distributed compute`

Zero-dependency coordinator, worker, and benchmark in one binary. Deterministic integer workloads, work stealing, tail hedging, re-queue on disconnect, bit-identical results on x86_64 and aarch64.

<a href="https://github.com/Roman-AI-Labs/CPU-PlusPlus"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="CPU-PlusPlus repository"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [RomanChat](https://github.com/Roman-AI-Labs/RomanChat)

`JavaScript` · `ES modules` · `Local-first AI`

Zero-build chat client for Ollama and OpenAI-compatible endpoints. Multi-endpoint manager, NDJSON/SSE streaming, reasoning blocks, edit-and-branch, TTFT/token telemetry, IndexedDB persistence.

<a href="https://github.com/Roman-AI-Labs/RomanChat"><img src="https://img.shields.io/badge/Repository-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="RomanChat repository"></a>

</td>
<td width="50%" valign="top">

### Also in the lab

`Go` · `PHP` · `Python`

**[SSHMesh](https://github.com/Roman-AI-Labs/SSHMesh)** keeps SSH connection entries isolated across mesh nodes. **[MeshHook](https://github.com/Roman-AI-Labs/MeshHook)** routes events and webhooks across machines. **[MeshLedger](https://github.com/Roman-AI-Labs/MeshLedger)** tracks shared devices, activity, or balances in an auditable ledger.

<a href="https://github.com/Roman-AI-Labs"><img src="https://img.shields.io/badge/All_Repositories-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="Roman AI Labs repositories"></a>

</td>
</tr>
</table>

---

## Stack & Principles

**Languages** &nbsp; `Rust` `C++20` `TypeScript` `Python` `Go` `JavaScript` `Kotlin` `PHP` `Bash`<br>
**Substrate** &nbsp; `Linux` `Termux` `PRoot` `ADB` `OpenSSH` `TLS 1.3` `POSIX sockets` `IndexedDB`<br>
**Principles** &nbsp; Local-first · Fail-closed · Least privilege · Runtime verification · Measured speedups only

---

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=Roman-AI-Labs&show_icons=true&theme=tokyonight&bg_color=0B1220&hide_border=true&title_color=22D3EE&icon_color=22D3EE&text_color=94A3B8&rank_icon=github&include_all_commits=true&count_private=true&custom_title=GitHub%20Signal" alt="GitHub Signal — Roman-AI-Labs stats" width="495">
</p>

<p align="center">
  <sub>Trail, BC · <a href="mailto:romanailabs@gmail.com">romanailabs@gmail.com</a></sub>
</p>
