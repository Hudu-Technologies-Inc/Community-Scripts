# Datto BCDR Magic Dash 3.0.7

Sync Datto BCDR backup health into **Hudu**: a **Datto BCDR** Magic Dash on each matched company, plus **device assets** with backup status on an asset layout you choose.

**In the ZIP:** this file and `Datto-BCDR-MD.exe` only. No API keys, passwords, or customer data. Copy both to any folder (Desktop, IT tools share, etc.) and run the EXE from there.

---

## Before you start

| Requirement | Why |
|-------------|-----|
| **Windows 10 or later** (desktop experience) | The app is a Windows desktop tool. **Windows Server Core** is not supported. |
| **Internet** | Talks to Hudu, Datto, and (first run) Microsoft / GitHub for dependency checks. |
| **PowerShell 7.5+** | Required to run the app. On first launch it can install a current build under your Windows profile if needed. |
| **Hudu** API user with rights to read/write **companies**, **Magic Dash**, and **assets** | Sync creates and updates dashboards and device records. |
| **Hudu URL** + **API key** | You enter these in the app (example: `https://your-hudu.example.com`). |
| **Datto BCDR REST API** **public** and **private** keys | Enter separately in the app (not one combined field). |
| **Task Scheduler** (optional) | Only if you use **automatic sync**. |

On first run, the EXE unpacks its files to a temp workspace and downloads the current **HuduAPI** module from the Hudu Technologies GitHub fork.

### Datto API keys

Create keys in the [Datto Partner Portal](https://auth.datto.com/login) under **Admin → Integrations → API Keys**. Leave the vendor/organisation dropdown **blank**. A key scoped to one organisation cannot read the partner-wide client list this tool needs; failures often look like a permissions problem instead of a bad key.

---

## Screen 1 — Connect to Hudu and DattoBCDR

| Field / control | What it does |
|-----------------|--------------|
| **Hudu instance URL** | Full URL of your Hudu site (e.g. `https://your-hudu.example.com`). |
| **Hudu API key** | From Hudu → API keys. |
| **Datto public key** | From Datto BCDR API credentials. |
| **Datto private key** | Paired with the public key; kept separate for clarity. |
| **Remember me on this Windows computer** | Saves connection details with **Windows DPAPI** under `%LOCALAPPDATA%\DATTO-BCDR-MAGIC-DASH\`. **Required** for **automatic sync**. Without it, you re-enter keys each launch (unless you connect again and check Remember me). |
| **Connect** | Tests Hudu and Datto, then opens the main workspace. Status text under the button shows progress or errors. |

---

## Screen 2 — Company matching (main window)

**Top line** — Shows that you are connected (including HuduAPI version when available).

**Center — two lists**

| List | What it shows |
|------|----------------|
| **Hudu companies** | All companies from Hudu (scroll to browse). |
| **Datto BCDR clients** | All Datto BCDR clients (scroll to browse). |

**How matching works**

1. Select **one** Hudu company and **one** Datto client.
2. Click **Match selected**.
3. Matched rows stay **highlighted in blue** and show which partner they are linked to.
4. Click a matched row on either side to focus that pair.
5. To change a pair, use **Unmatch selected**, then match again.

**Buttons (top of matching area)**

| Button | What it does |
|--------|----------------|
| **Match selected** | Saves a new Hudu ↔ Datto pair. Both sides must be selected; each company/client can only be in one active match. |
| **Unmatch selected** | Removes the saved pair for the current selection so you can match differently. |
| **Connection settings** | Returns to the connect screen (change URL/keys or Remember me). |

**Status line** — Shows **Working…** during operations, then a short result (sync counts, errors, schedule info, etc.).

You must have **at least one match** before **Sync now** is useful. Repeat matching for every customer you want on the dash.

---

## Right panel — Sync, layout, cleanup, schedule

### Sync

| Control | What it does |
|---------|----------------|
| **Sync now** | For **all saved matches**, updates **Magic Dash** tiles and **device assets** in Hudu. Asks for confirmation first. Large fleets may take several minutes. Results show tiles updated and assets created/updated/archived. |

### Sync timing

These settings affect how the **Magic Dash** looks (stale backup wording and time display). They are saved per Hudu/Datto connection on this PC.

| Control | What it does |
|---------|----------------|
| **Stale backup threshold (hours, 1–720)** | How old a backup can be before the dash treats it as stale. Default **24**. |
| **Display time zone** | Time zone used when showing times on the dash. Defaults to your PC’s zone. |
| **Save sync settings** | Writes the values above to local settings (used on the next sync). |

### Hudu asset layout

Device assets are created/updated under **one** Hudu asset layout you bind here.

| Control | What it does |
|---------|----------------|
| **Status text** (above layout dropdown) | Shows whether a layout is bound and its ID. |
| **Layout dropdown** | Lists layouts after you load them; pick one to bind or repair. |
| **Load layouts** | Refreshes the list from Hudu and shows the current binding. |
| **Repair and bind** | Activates the **selected** layout for this tool, adds any **missing Datto BCDR table fields** (including **Asset Details** if needed), and saves the binding. Confirms before making changes. |
| **New layout name** | Name for a brand-new layout in Hudu. |
| **Create and bind** | Creates that layout in Hudu, binds it, and adds required fields. Confirms first. |

**Sync now** can update tiles without assets if no layout is bound; binding a layout enables device asset sync.

### Magic Dash cleanup

Use when you need to remove **orphan or duplicate** Datto BCDR dashboards in Hudu (not routine daily use). The older script bundle could warn about unmatched companies that still had a dash; this app does not add those warnings on sync—use **Scan tiles** and **Delete selected tile** when you need to clean up.

| Control | What it does |
|---------|----------------|
| **Scan tiles** | Searches Hudu companies for Datto BCDR Magic Dashes and fills the dropdown. |
| **Dropdown** | Pick a specific tile to remove. |
| **Delete selected tile** | Permanently deletes the selected Magic Dash. **Confirmation required.** |

### Automatic sync

Runs **`Datto-BCDR-MD.exe --scheduled`** in the background while **you are signed in** to Windows. Uses the same matches and settings as manual sync.

| Control | What it does |
|---------|----------------|
| **Interval in hours (1–48)** | How often the task repeats (default **24**). |
| **Save schedule** | Creates or updates Windows Task Scheduler job **`DATTO-BCDR-MAGIC-DASH GUI Sync`** pointing at **this** EXE path. Requires **Remember me** and a successful connect. |
| **Check schedule** | Shows whether the task exists, its state, and **next run** time. |
| **Disable** | Removes the scheduled task for this app. Confirmation required. |

**Important:** If you move the EXE to a new folder, open it from the new location and click **Save schedule** again so the task points at the right path.

---

## Recommended first-time setup

1. Run **`Datto-BCDR-MD.exe`** from the folder where you keep it.
2. Enter Hudu URL, Hudu API key, Datto public key, Datto private key. Turn on **Remember me** if you want saved credentials or automatic sync.
3. Click **Connect** and wait for the workspace.
4. **Hudu asset layout:** enter a name (e.g. `Datto BCDR Devices`) → **Create and bind**, or **Load layouts** → select one → **Repair and bind**.
5. **Company matching:** pick one Hudu company and one Datto client → **Match selected**. Repeat for each customer.
6. Click **Sync now** → confirm → in Hudu, open a company and check the **Datto BCDR** Magic Dash.
7. (Optional) Set **Interval in hours** → **Save schedule** → **Check schedule** to verify next run.

---

## Datto health and “Attention needed”

**Archived**, **Paused**, and **Parked** Datto assets are treated as intentionally inactive. They do **not** increase **Attention needed** on the company tile. Real problems (stale backups, appliance issues, unprotected volumes, etc.) still show as warnings.

---

## Upgrading

- **GUI (this EXE):** Replace the EXE (and README) with the new version. If **Remember me** was on, matches and layout binding on **the same PC** usually remain under `%LOCALAPPDATA%\DATTO-BCDR-MAGIC-DASH\`.
- **From the old script zip (`setup.ps1` / `run.ps1`):** Switch to **`Datto-BCDR-MD.exe`** and this README. Settings beside `run.ps1` are not used—connect again with **Remember me** and re-create matches if needed. If you had automatic sync, disable or delete the old scheduled task **`DATTO-BCDR-MAGIC-DASH Sync`** in Task Scheduler, then use **Save schedule** here (task name **`DATTO-BCDR-MAGIC-DASH GUI Sync`**).
- **Old command-line `run.ps1` workflow:** Only relevant if you still use a full source tree and `config.json` beside `run.ps1`; most operators should use this EXE only.

---

## Support notes

- More matched companies and devices = longer **Sync now** and scheduled runs.
- If **Save schedule** fails, use the same Windows user that will run the sync, ensure Task Scheduler is available, and run **Save schedule** from the EXE’s **current** folder path.
- **Disable** automatic sync before uninstalling or if you no longer want background updates.
- Credentials and matches live only on **this computer** in `%LOCALAPPDATA%\DATTO-BCDR-MAGIC-DASH\` (when Remember me is used). They are **not** inside the ZIP or EXE you distribute to others.