# Praesidium

A standalone defensive endpoint guardian for Windows. It watches your PC for
viruses, malware, ransomware and intrusive/rogue AI agents — suspicious processes,
outbound connections, and startup/persistence changes — and alerts you (or, in
Watch & Act mode, automatically stops them).

- **No install of Python needed** — it's a single self-contained EXE.
- **Works with no AI model** (built-in detection rules), or you can give it a
  local/cloud AI brain in Settings for smarter judgment.
- **Self-updating** — checks this repo for the latest version and updates itself.

## Get it

Download the latest **`Praesidium-setup.zip`** from the
[Releases](../../releases) page, unzip, and run **`PraesidiumSetup.bat`** as admin.

## What it watches

- Running processes & their command lines
- Outbound TCP connections
- Persistence (Run keys, scheduled tasks, startup items)

It never sends your data anywhere — everything runs locally.
