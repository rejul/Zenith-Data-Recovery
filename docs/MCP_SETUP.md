# Zenith Data Recovery — MCP Server Setup (`v0.2.0-alpha`)

`zenith-mcp` exposes Zenith Data Recovery as a standard **Model Context Protocol (MCP)** server so **Claude Desktop**, **Antigravity**, **Cursor**, **Windsurf**, and **any external/cloud AI agent** can list drives, scan unknown partitions, unlock BitLocker volumes, scan filesystems/images/DVRs, search & recover files, repair corrupted media/documents, and run mobile recovery directly from chat.

---

## 1. Where to Find `zenith-mcp.exe`

`zenith-mcp.exe` is **bundled directly with Zenith Data Recovery**:
- **Portable edition:** `zenith-mcp.exe` sits right next to `ZenithDataRecovery.exe`.
- **Installed edition (NSIS):** `<InstallDir>\resources\mcp\zenith-mcp.exe`.
- **Building from source:**
  ```powershell
  cargo build --release -p zenith-mcp
  # Output: target\release\zenith-mcp.exe
  ```

---

## 2. Generate an Access Token in the App

1. Open **Zenith Data Recovery** and go to **AI Integration** in the left sidebar.
2. Scroll to **MCP & Agent Access (Claude, Antigravity, Cursor & Cloud)**.
3. Click **Generate Token** to create a `zn_live_...` access token (stored in **Windows Credential Manager**).
4. Use **Copy Stdio JSON** or **Copy HTTP/SSE JSON** directly from that card.

---

## 3. Option A — Connect Local AI Agents via `stdio` (Recommended for Desktop Agents)

Use this for **Antigravity**, **Claude Desktop**, **Cursor**, or **Windsurf** running on the same Windows PC.

### Antigravity (`~/.gemini/config/mcp_config.json`) & Claude Desktop (`%APPDATA%\Claude\claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "zenith-data-recovery": {
      "command": "C:\\path\\to\\zenith-mcp.exe",
      "args": [],
      "env": {
        "ZENITH_MCP_TOKEN": "zn_live_your_generated_token"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json` or Cursor Settings -> MCP)
```json
{
  "mcpServers": {
    "zenith-data-recovery": {
      "command": "C:\\path\\to\\zenith-mcp.exe",
      "args": [],
      "env": {
        "ZENITH_MCP_TOKEN": "zn_live_your_generated_token"
      }
    }
  }
}
```

> **Windows Administrator Note:** To scan raw physical drives (`\\.\PhysicalDrive0`, `\\.\D:`), launch your MCP client (or terminal) as Administrator. Disk images (`.dd`, `.img`, `.vhd`, `.vhdx`), BitLocker images, corrupted files, and mobile backup folders work without Administrator privileges.

---

## 4. Option B — Connect Another AI Agent / Cloud Tool via `HTTP/SSE`

Use this when connecting **another AI agent, custom script, LangChain/CrewAI/AutoGen tool, or a cloud tunnel** (e.g., Cloudflare Tunnel / ngrok) to Zenith:

1. In **AI Integration -> MCP & Agent Access**, enter a port (default `4789`) and click **Start HTTP/SSE Server** (or run `zenith-mcp.exe --http 4789 --token zn_live_...`).
2. Your agent connects to:
   - **Streamable HTTP (`POST`)**: `http://127.0.0.1:4789/mcp`
   - **SSE Stream (`GET`)**: `http://127.0.0.1:4789/mcp` (or `/sse`)
   - **Health Check (`GET`)**: `http://127.0.0.1:4789/health`
3. Include the Bearer token header on every request:
   ```
   Authorization: Bearer zn_live_your_generated_token
   ```

### Example MCP Client Config (HTTP/SSE)
```json
{
  "mcpServers": {
    "zenith-data-recovery": {
      "url": "http://127.0.0.1:4789/mcp",
      "headers": {
        "Authorization": "Bearer zn_live_your_generated_token"
      }
    }
  }
}
```

### Example `curl` Test from Another Agent / Script
```bash
curl -X POST http://127.0.0.1:4789/mcp \
  -H "Authorization: Bearer zn_live_your_generated_token" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## 5. Available MCP Tools (10 Tools)

- `list_drives` — List physical & logical drives
- `scan_unknown_partitions` — Search for unknown, lost, deleted, or unallocated Windows/Linux/Apple partitions (MBR/GPT + lost filesystem scan)
- `probe_bitlocker` — Check if a drive or image is BitLocker-encrypted (`-FVE-FS-`)
- `scan_drive_or_image` — Scan NTFS, FAT/exFAT, ext2/3/4, APFS, HFS/HFS+, DVR (`WFS`, `Hikvision`, `Dahua`, `AvTech`), BitLocker, or Deep Scan (`380+` formats)
- `select_by_type` — Select recoverable `entry_ids` by category (`photos`, `videos`, `documents`, `audio`, `archives`) or extension
- `search_recovered_files` — Browse or search recovered files in a case DB
- `recover_files` — Restore selected `entry_ids` to an output folder
- `repair_corrupted_file` — Repair MP4/MOV/H.264, JPEG/PNG/BMP, PDF, and DOCX/XLSX/PPTX/ZIP
- `list_mobile_sources` — Discover iOS backups and optional USB devices
- `scan_mobile_source` — Scan iOS backups or Android devices/dumps + SQLite Delete Record carving
