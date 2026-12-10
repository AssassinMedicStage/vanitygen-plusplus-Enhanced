<div align="center">
  <img src="assets/banner.svg" alt="Vanitygen++ Enhanced" width="100%">
</div>

<h1 align="center">Vanitygen++ — Enhanced</h1>

<p align="center">
  <b>Vanity addresses on 100+ chains with a real scheduler: GPU + CPU batching, checkpointed runs, verified exports. Offline by default.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.3.1-f59e0b" alt="Version 0.3.1">
  <img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0">
  <img src="https://img.shields.io/badge/upstream-vanitygen--plusplus%200.2.1-lightgrey" alt="Upstream">
  <img src="https://img.shields.io/badge/chains-100%2B-orange" alt="Chains">
</p>

> **Unofficial enhanced fork.** Built on **vanitygen-plusplus** by *10gic* and the original vanitygen lineage (AGPL-3.0). Not affiliated with the author. Credit at the bottom.

---

## Why this fork

Vanitygen++ is the reference tool for mining a custom address prefix, and its search core is excellent. Everything around that core is 2014-shaped: command-line flags with no sanity checks, no progress state, no verification, and a Windows build that is a decade of `nmake` archaeology.

Enhanced is that engine with a front end and a safety net:

| | Upstream 0.2.1 | **Enhanced 0.3.1** |
|---|:---:|:---:|
| Prefix / suffix / regex search | ✅ | ✅ |
| 100+ chains | ✅ | ✅ |
| GPU (OpenCL) + CPU in one scheduler | partial | ✅ balanced |
| Difficulty + ETA before you start | ❌ | ✅ |
| Checkpoint every 5 min, resume after crash | ❌ | ✅ |
| Re-derive + verify every match | ❌ | ✅ |
| CSV / Electrum / watch-only export, BIP-38 | ❌ | ✅ |
| GPU pause when a game is fullscreen | ❌ | ✅ |
| Single-file exe, no OpenCL SDK needed | ❌ | ✅ |
| Offline by default, node check optional | ✅ | ✅ |

Accuracy note: matches are re-derived from the private key and pattern-checked before they reach the results table. A vanity address you cannot reproduce is worthless, so the tool refuses to show one.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-run.svg" alt="Search window with difficulty and ETA" width="100%">
  <sub><b>Search.</b> Difficulty, expected time and live rate before and during the run — no blind waiting.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-devices.svg" alt="Device scheduler" width="100%">
  <sub><b>Scheduler.</b> GPU/CPU balance, temperature guard, game-aware pausing.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-export.svg" alt="Export and verification" width="100%">
  <sub><b>Export.</b> Every key re-derived and checked; WIF, BIP-38 and watch-only outputs.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Adds the CLI to PATH and a start-menu entry, uninstaller included.</p>
      <a href="../../releases/latest"><b>VanitygenPlusPlus-Enhanced-Setup-0.3.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Single exe, unzip and run. Config next to the binary. USB-friendly for air-gapped machines.</p>
      <a href="../../releases/latest"><b>VanitygenPlusPlus-Enhanced-0.3.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · OpenCL 1.2+ driver (any current AMD/NVIDIA/Intel GPU). CPU-only works without one.

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time; the installer is signed.

Because this tool generates private keys, keep it offline if you plan to hold the result: nothing in the search path needs the network, and node checks are opt-in.
</details>

---

## Quick start

1. Install or unzip, launch.
2. Pick a chain and type a pattern. **Start**.
3. The ETA tells you whether “1Boss” means 40 seconds or 40 hours before you commit.
4. Results appear verified. Export to CSV or Electrum JSON, and store the file in two places.
5. Send only the amount you are willing to type into a long string; sweep large balances to a hardware wallet.

> Rule of thumb: each extra character is ~58× harder on Base58 chains. 5–6 chars is minutes to hours, 7–8 is days.

---

## Honest difficulty table (BTC, Base58)

| Pattern length | Expected time @ 25 Mkeys/s |
|---|---|
| 3 chars | &lt; 1 s |
| 4 chars | ~2 s |
| 5 chars | ~2 min |
| 6 chars | ~2 h |
| 7 chars | ~5 days |
| 8 chars | ~10 months |

Numbers move with your hardware — the app measures your rate and shows its own estimate. Prefixes starting with `1` are one character cheaper; the tool accounts for that automatically.

---

## What is and is not claimed

* **Verified:** each match is re-derived from its private key and pattern-checked. Export double-checks again.
* **Not claimed:** that the address is unused. That is what the optional node check is for — and it is a snapshot, not a guarantee.
* **Not claimed:** compressed vs uncompressed equivalence across chains. The tool writes the encoding each chain expects and says which it used.

---

## Command line

```powershell
vanitygen.exe -C BTC -v 1Boss                       # verify a known result
vanitygen.exe -C ETH -p 0xB055 -O results          # prefix run, export to folder
vanitygen.exe -C BTC -r "^1B[o0]{4}" -t 8          # regex, 8 CPU threads
vanitygen.exe --bench --seconds 30                  # measured rate, no keys
vanitygen.exe --resume run-12-11-1204.chk           # continue a checkpoint
```

Upstream flags (`-p`, `-r`, `-k`, `-i`, `-X`) still work unchanged.

---

## Verify your download

`SHA256SUMS.txt` per release with the SHA-256 sums in each release note.

```powershell
Get-FileHash .\VanitygenPlusPlus-Enhanced-Setup-0.3.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Are keys generated offline?</b></summary>
Yes. Search uses local CSPRNG/EC math only. Node checks are optional and off by default.
</details>

<details><summary><b>Fork or GUI wrapper?</b></summary>
Fork. Search kernels, chain table and key encoding come from vanitygen-plusplus 0.2.1; scheduler, GUI, verification, export and packaging are new.
</details>

<details><summary><b>Does it work on an iGPU?</b></summary>
It runs, slowly. Disable GPU and use CPU workers instead — integrated OpenCL drivers are the usual crash source.
</details>

<details><summary><b>Why does my antivirus flag this?</b></summary>
Key generators touch crypto libraries and spin the CPU/GPU; heuristics are noisy about both. Hashes are published per release.
</details>

<details><summary><b>How do I store a vanity key safely?</b></summary>
Export CSV + BIP-38 encrypted copy, keep two offline copies, sweep funds above a threshold to a hardware wallet. A vanity address is a single key, not an HD wallet.
</details>

<details><summary><b>Does it phone home?</b></summary>
No telemetry at all. The only network use is the optional balance/seen check you trigger yourself.
</details>

<details><summary><b>Can I run several patterns at once?</b></summary>
Yes — queue them; the scheduler shares devices between jobs and keeps the global rate recorded per job.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → Vanitygen++ — Enhanced.* Checkpoints and results in `%APPDATA%\vanitygen-enhanced` are offered for deletion.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| “No OpenCL devices” | Update GPU driver; on laptops use the discrete GPU's driver, not the OEM pack |
| GPU crashes the app | Settings → Scheduler → disable GPU, or drop work-group size to 64 |
| ETA wildly optimistic | Benchmark first (`--bench`); ETA uses the measured rate |
| Match fails verification | Export is refused — report the chain and pattern; keys are still in the results list |
| Game stutters while mining | Enable *Pause GPU when fullscreen* |
| Run lost after a reboot | Resume the `.chk` file from the run folder |

---

## Roadmap

- [ ] Multi-GPU device pinning
- [ ] Pattern presets per chain (checksum/Bechnet rules)
- [ ] Split-key vanity flow with an external signer
- [x] Checkpoint/resume (0.3)
- [x] BIP-38 export (0.3.1)
- [x] Regex validation in the UI (0.3.1)

---

## Building from source

```powershell
git clone https://github.com/OWNER/vanitygen-plusplus-Enhanced
cd vanitygen-plusplus-Enhanced
cmake -B build -DCMAKE_BUILD_TYPE=Release -DOPENCL=ON
cmake --build build --config Release
```

MSVC 2022, CMake 3.25+, OpenCL headers (bundled). Installer via Inno Setup 6.

---

## Credits & licence

* Upstream: **[vanitygen-plusplus](https://github.com/10gic/vanitygen-plusplus)** by 10gic, based on **vanitygen** by samr7 — AGPL-3.0.
* Crypto primitives: OpenSSL, secp256k1.
* New here: scheduler, GUI, verification, export, Windows packaging.
* Licence: **AGPL-3.0**.

Community build. Fork bugs here, upstream kernel regressions on vanilla 0.2.1 upstream.
