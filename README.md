# Claude Desktop + Firefox (instead of Brave/Chrome + Claude extension)

Lets Claude Desktop open, read, click and screenshot websites in **Firefox**, using
Mozilla's official **Firefox MCP server**. It runs in its own Firefox profile named **"Claude"**, so your everyday profile stays out of reach.

> **Why not convert the Claude Chrome extension to a Firefox add-on?**
> Its core (screenshots, clicks, typing, console/network) is built on Chrome's
> `chrome.debugger` API, and Firefox add-ons don't have that API. It also uses sidePanel, offscreen
> and tabGroups, and it is proprietary code. The MCP server is the supported way to do this.

Tested on: Ubuntu, GNOME on **Wayland**, Firefox 161 (apt/Mozilla build, not snap),
Node 20.20.2 via nvm, `@mozilla/firefox-mcp` 0.11.1.

---

## 0. Prerequisites

| Need | Check | Notes |
|---|---|---|
| Firefox (native/apt build) | `which firefox; readlink -f "$(which firefox)"; firefox --version` | If it is the **snap**, see *Snap Firefox* at the end. |
| Node.js **≥ 20.19** | `node -v` | Ubuntu's apt node is often v18 (too old). Use nvm: `nvm install 20 && nvm use 20`. |
| Claude Desktop installed | `ls ~/.config/Claude/` | The config file lives here. |
| Session type | `echo $XDG_SESSION_TYPE` | `wayland` or `x11`. Needed in step 4. |

Run everything below as **your normal user** (not root).

---

## 1. Find the full path to node/npx

Claude Desktop is launched from the desktop menu and **does not load nvm**, so you
must give it absolute paths.

```bash
which npx
# e.g. /home/<user>/.nvm/versions/node/v20.20.2/bin/npx
```

Write down this folder (without `/npx`). It is `NODE_BIN` below.

---

## 2. Create the "Claude" Firefox profile

1. Close nothing; open Firefox normally.
2. Create a new profile named **Claude** (profile menu → *New profile*, or go to
   `about:profiles` → *Create a New Profile*).
3. Find its folder: in that profile open `about:profiles` (or `about:support` →
   *Profile Folder*) and copy the **Root Directory**, e.g.
   `/home/<user>/.config/mozilla/firefox/gWqCiyqS.Profile 2`
   (older setups: `~/.mozilla/firefox/xxxx.Claude`).
   Profiles made with Firefox's new profile manager **are not listed in
   `profiles.ini`**, so `about:profiles` is the reliable way to find the folder.
4. **Close the Claude profile window.** Only one Firefox can use a profile at a time.

That folder is `PROFILE_DIR` below. Your default profile stays the default.

---

## 3. Mark the profile so the MCP uses it directly

By default the MCP refuses to use an existing Firefox profile. Instead it creates an
empty `firefox_mcp_profile` sub-folder inside it. An empty marker file tells it to
use the folder itself:

```bash
touch "PROFILE_DIR/.firefox-mcp"
```

---

## 4. Collect the display variables (this step is essential)

Claude Desktop starts MCP servers with an almost **empty environment** (no display).
Without these values Firefox dies with
`Process unexpectedly closed with status 1` / `no DISPLAY environment variable specified`.

Run in a terminal inside your desktop session:

```bash
echo "XDG_SESSION_TYPE=$XDG_SESSION_TYPE"
echo "WAYLAND_DISPLAY=$WAYLAND_DISPLAY"
echo "DISPLAY=$DISPLAY"
echo "XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR"
echo "DBUS_SESSION_BUS_ADDRESS=$DBUS_SESSION_BUS_ADDRESS"
echo "XAUTHORITY=$XAUTHORITY"
```

Typical results:
- **Wayland:** `WAYLAND_DISPLAY=wayland-0`, `XDG_RUNTIME_DIR=/run/user/1000`,
  `DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus`
- **X11:** `DISPLAY=:0` (or `:1`), plus `XAUTHORITY` if it's set

---

## 5. Add the Firefox MCP to Claude Desktop

1. **Quit Claude Desktop completely** (tray icon → Quit). Otherwise it may overwrite the file.
2. Back up the config:
   ```bash
   cp ~/.config/Claude/claude_desktop_config.json ~/.config/Claude/claude_desktop_config.json.bak
   ```
3. Edit `~/.config/Claude/claude_desktop_config.json` and add a `firefox` entry
   inside `"mcpServers"`. Create `"mcpServers": { }` if it doesn't exist, and **keep
   every other key already in the file**.

**Wayland version** (replace `<user>`, the Node version, the profile path and the uid `1000` with your values):

```json
{
  "mcpServers": {
    "firefox": {
      "command": "/home/<user>/.nvm/versions/node/v20.20.2/bin/npx",
      "args": [
        "-y", "@mozilla/firefox-mcp@0.11.1",
        "--firefox-path", "/usr/bin/firefox",
        "--profile-path", "/home/<user>/.config/mozilla/firefox/gWqCiyqS.Profile 2",
        "--viewport", "1400x900",
        "--tool-preset", "developer"
      ],
      "env": {
        "PATH": "/home/<user>/.nvm/versions/node/v20.20.2/bin:/usr/local/bin:/usr/bin:/bin",
        "WAYLAND_DISPLAY": "wayland-0",
        "XDG_RUNTIME_DIR": "/run/user/1000",
        "DBUS_SESSION_BUS_ADDRESS": "unix:path=/run/user/1000/bus",
        "XDG_SESSION_TYPE": "wayland",
        "MOZ_ENABLE_WAYLAND": "1"
      }
    }
  }
}
```

**X11 version**: use the same entry, but replace the display lines in `env` with:

```json
        "DISPLAY": ":0",
        "XAUTHORITY": "/home/<user>/.Xauthority",
        "XDG_RUNTIME_DIR": "/run/user/1000",
        "DBUS_SESSION_BUS_ADDRESS": "unix:path=/run/user/1000/bus"
```

Notes:
- The **profile path contains a space**. In JSON that's fine; keep it as one string.
- `--tool-preset developer` adds console + network tools. Use `basic` for fewer tools.
- Don't use `--connect-existing`. That mode only attaches to a Firefox you start
  yourself with `--marionette`, and it's easy to end up automating your main profile.
- Validate the JSON before saving:
  `python3 -m json.tool ~/.config/Claude/claude_desktop_config.json >/dev/null && echo OK`

---

## 6. (Optional) Pre-download geckodriver

On the first run the MCP downloads geckodriver automatically through Selenium Manager.
If that first launch fails, run the download yourself once (after Desktop has
started the MCP at least once, so the package is in the npx cache):

```bash
SM=$(find ~/.npm/_npx -path '*selenium-webdriver/bin/linux/selenium-manager' | head -1)
"$SM" --browser firefox --browser-path /usr/bin/firefox --language-binding javascript
ls ~/.cache/selenium/geckodriver/linux64/*/geckodriver
```

---

## 7. Start and test

1. Start Claude Desktop. Settings → Developer (or the tools/connectors menu) should
   list **firefox** as running.
2. Make sure the Claude profile isn't already open in a Firefox window.
3. In a new chat, ask:
   *"Use the Firefox tool to open https://example.com, take a screenshot and summarize it."*
4. A **separate Firefox window** opens on the Claude profile. Log into the sites you
   want Claude to work on **once**. The logins are kept in that profile.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Process unexpectedly closed with status 1` | Display vars missing. Redo step 4/5 (`WAYLAND_DISPLAY` / `DISPLAY` etc. in `env`), then fully restart Desktop. |
| Claude says it can only *connect* to an existing Firefox | The config still has `--connect-existing`, or Desktop wasn't restarted. Fix the args, quit Desktop fully, start a **new chat**. |
| Firefox opens with an empty profile and no logins | The `.firefox-mcp` marker is missing (step 3). The MCP then uses `PROFILE_DIR/firefox_mcp_profile`. |
| "Profile already in use" / launch fails after you used the profile yourself | Close every Firefox window on the Claude profile and retry. |
| Server won't start / disconnected | The Node path is wrong or too old (needs ≥ 20.19). Check the `command` and `PATH` in the config. After an nvm upgrade, update both paths. |
| Cloudflare / "verify you are human" pages | Automated Firefox sets `navigator.webdriver`. Solve the challenge manually in that window. |
| Need the real error text | Add `"--log-file", "/home/<user>/.firefox-mcp/mcp.log"` to `args`, restart Desktop, then read the log. Desktop's own log: `~/.config/Claude/logs/mcp-server-firefox.log`. |

### Snap Firefox
With the Ubuntu **snap**, profiles live under `~/snap/firefox/common/.mozilla/firefox/`,
and the snap's sandbox can block an external geckodriver. The simplest fix is Mozilla's
apt build of Firefox. Otherwise use `"--firefox-path", "/snap/bin/firefox"` and put the
snap's own geckodriver (`/snap/firefox/current/usr/lib/firefox/geckodriver`) first in
`PATH`. That setup is untested.

---

## Things to keep in mind
- Claude has full access to whatever you're logged into **in the Claude profile**.
  Keep banking and other sensitive accounts in your normal profile.
- On first run the MCP writes automation settings (a `user.js`) into the Claude
  profile. For example, it won't restore previous tabs. That's expected for a dedicated profile.
- The `@0.11.1` version is pinned. To upgrade, change the version in `args`, then restart Desktop.
