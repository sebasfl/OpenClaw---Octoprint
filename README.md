# 🖨️ OctoPrint Skill for OpenClaw

Control your 3D printer via OctoPrint from Telegram using OpenClaw.

## Features

- Check printer status and temperatures
- Control movement (jog, home)
- Set temperatures (hotend, bed)
- Take camera snapshots and send to Telegram
- Start, pause, resume, cancel prints
- Send custom G-code commands

## Installation

1. **Create the skill folder:**

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\.openclaw\workspace\skills\octoprint" -Force
```

2. **Copy `SKILL.md`** to that folder

3. **Add to `openclaw.json`:**

```json
{
  "skills": {
    "entries": {
      "octoprint": {
        "enabled": true,
        "env": {
          "OCTOPRINT_URL": "http://YOUR_IP:5000",
          "OCTOPRINT_API_KEY": "YOUR_API_KEY",
        }
      }
    }
  }
}
```

4. **Add exec approval and restart:**

```powershell
openclaw approvals allowlist add "curl.exe*"
openclaw gateway restart
```

## Configuration

| Variable | Description |
|----------|-------------|
| `OCTOPRINT_URL` | OctoPrint base URL|
| `OCTOPRINT_API_KEY` | API key from OctoPrint Settings → API |
| `OCTOPRINT_SNAPSHOT_URL` | Camera snapshot URL |

## Usage

Just talk to your bot:

- "What's the printer status?"
- "Home the printer"
- "Heat bed to 60"
- "Take a photo"
- "List files"
- "Print benchy.gcode"
- "Pause" / "Resume" / "Cancel"

## Notes

- Windows only (uses `curl.exe`)
- Telegram integration is optional (for camera snapshots)

