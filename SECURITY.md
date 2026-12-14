# Security Policy

## Supported Versions

Only the latest alpha/beta release published on **GitHub Releases** is supported for security and stability fixes.

| Version | Supported |
|---|---|
| `0.1.0-alpha` (latest) | Yes |
| Older builds | No |

---

## Local-First Security Architecture

Zenith Data Recovery is designed to run completely locally on your Windows PC:

- **Read-Only Drive Access:** Scanning opens target volumes, physical disks, and disk images in read-only mode. Recovered files are written only to the destination folder you explicitly choose (with same-drive and low-space warnings).
- **Safe Copy-Out & Verification:** Recovered files are written to temporary `.tmp` paths first, verified with SHA-256 hashes, and atomically renamed only after completion.
- **Credential Storage (Optional AI Integration):** If you enable optional Bring-Your-Own-Key (BYOK) AI assistance (`Gemini`, `OpenAI`, or local `Ollama`), API keys are stored encrypted in **Windows Credential Manager**—never in plain-text config files or the case SQLite database.
- **Zero Telemetry / Zero Unsolicited Network Calls:** Nothing leaves your machine unless you explicitly configure an AI provider and click **Test Connection** or trigger an AI naming/reassembly action.

---

## Verifying Official Downloads

Official `v0.1.0-alpha` builds are currently **unsigned** (Windows SmartScreen may display *"Windows protected your PC"*). Always verify the archive's SHA-256 checksum against [`SHA256SUMS.txt`](SHA256SUMS.txt) before running:

```powershell
Get-FileHash .\ZenithDataRecovery-0.1.0-alpha-portable.zip -Algorithm SHA256
```

Compare the printed hash with the value in `SHA256SUMS.txt`.

---

## Reporting a Vulnerability

If you discover a security issue (for example, path traversal in recovery output, unsafe handling of malformed filesystem metadata, or credential leakage):

1. **Do not** open a public GitHub Issue with exploit details.
2. Report the issue privately via GitHub's **Report a vulnerability** (Security Advisories) tab with steps to reproduce, affected version, and impact.
3. You will receive an acknowledgement and a coordinated fix timeline before any public disclosure.
