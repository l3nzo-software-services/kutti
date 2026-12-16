# Security & Integrity Policy

**Product:** Kutti Desktop (`Windows x64 EXE & MSIX`)  
**Publisher:** L3NZO Software Services (`MSME Reg: UDYAM-TN-25-0064013`)

---

## 1. Distribution & Integrity Verification

Official compiled installers are published only through:
- **Official Portal:** https://l3nzo.web.app/kutti
- **GitHub Releases:** https://github.com/l3nzo-software-services/kutti/releases
- **Microsoft Store:** Kutti by L3NZO Software Services

Verify your standalone download before running using the attached `Kutti_1.0.0_x64.sha256.txt` checksum file in Windows PowerShell:

```powershell
Get-FileHash .\Kutti_1.0.0_x64.exe -Algorithm SHA256
Get-FileHash .\Kutti_1.0.0_x64.msix -Algorithm SHA256
```

---

## 2. Privacy & Runtime Security Guarantees

- **Zero Telemetry & Offline First:** Kutti stores preferences and Quick Desk notes locally on your device. No analytics, tracking scripts, ads, or user accounts exist. Only explicit user-requested checks (`weather?`, `internet?`, manual/release version checks) use HTTPS.
- **Strict Execution Sandboxing:** Embedded UI enforces strict offline Content Security Policy rules (`default-src 'self'`, `object-src 'none'`, `frame-src 'none'`, `form-action 'none'`).
- **Safe File & Folder Handling:**
  - Quick Desk `/find` blocks UNC network share paths and symbolic links, and highlights executables/scripts safely in File Explorer instead of directly executing them.
  - `/arrange` protects Windows system folders, drive roots, symlinks, desktop shortcuts, and software project directories, and supports single-step `/undo` rollback.

---

## 3. Proprietary Intellectual Property Notice

Kutti is proprietary closed-source commercial software owned by **L3NZO Software Services**. Public repositories host official compiled binaries, checksums, and user documentation only. Unauthorized reverse engineering, decompilation, disassembly, modification, or redistribution is prohibited under [LICENSE](LICENSE).

---

## 4. Reporting Security Issues

If you identify a vulnerability or integrity concern in an official release, please report it privately to `l3nzo.support@gmail.com` or via https://l3nzo.web.app/kutti.
