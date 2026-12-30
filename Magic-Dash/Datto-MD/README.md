# Datto BCDR Magic Dash

This tool copies Datto BCDR backup health into **Hudu**. Each matched company gets a
**Magic Dash** tile showing backup status at a glance, plus optional **device assets**
with per-machine backup detail.

---

## Read this first

**Run the application as administrator if you want the sync to run while you are signed
out, the screen is locked, or nobody is logged in.**

Right-click `Datto-BCDR-MD.exe` → **Run as administrator**, then save your schedule. Do
that once and the sync keeps running whenever the PC is powered on.

If you skip this, everything still works — but Windows will only let the sync run **while
you are signed in**. That is the single most common reason a dashboard silently goes stale
for weeks. The app tells you which mode you are in: click **Check schedule** and it says
either *"Runs whether or not you are signed in"* or *"Runs ONLY while you are signed in"*.

See [Running while signed out](#running-while-signed-out) for the full explanation.

---

## What you need

- **Windows 10 or later.**
- **Internet access** to Hudu, Datto, and GitHub.
- **PowerShell 7.5 or later.** If it is already installed, the app uses it and downloads
  nothing. If it is missing, the app installs it using **winget**, or Microsoft's signed
  installer when running as an administrator. Installing it yourself first from
  <https://aka.ms/powershell> skips this step entirely.
- **A Hudu API key**, from an account that can read and write companies, Magic Dash tiles,
  and assets — plus your Hudu address, for example `https://your-hudu.example.com`.
- **Datto BCDR API keys** — the **public** and **private** key, entered separately.
- **Administrator rights**, if you want automatic sync to run while signed out.

The ZIP contains only this README and `Datto-BCDR-MD.exe`. No API keys or customer data
are included.

### Where to put the EXE

Put it somewhere permanent and local, such as `C:\Tools\` or `C:\ProgramData\Datto-BCDR-MD\`.

The scheduled task records the exact path of the EXE. If the file later moves, gets
deleted, or stops being available, the task fails quietly and the dashboard stops updating.

**Avoid OneDrive, Desktop, and Downloads.** A OneDrive folder is the worst case: Files
On-Demand can make the EXE unavailable on disk even though it still appears in Explorer,
and the scheduled task then fails every time with nothing obvious to see.

---

## First-time setup

1. **Right-click `Datto-BCDR-MD.exe` → Run as administrator.**
   (A normal double-click is fine if you do not need the sync to run while signed out.)

2. Enter your **Hudu URL**, **Hudu API key**, **Datto public key**, and **Datto private
   key**. Tick **Remember me** — this is required for automatic sync.

3. Click **Connect** and wait for the main window.

4. Under **Hudu asset layout**, either type a name such as `Datto BCDR Devices` and click
   **Create and bind**, or click **Load layouts**, pick an existing one, and click
   **Repair and bind**. The app adds the field it needs if the layout does not have it.

5. Under **Company matching**, select one Hudu company and one Datto client, then click
   **Match selected**. Repeat for each customer. One Hudu company pairs with one Datto
   client.

6. Click **Sync now** and confirm. Open that company in Hudu — the **Datto BCDR** Magic
   Dash tile should be there.

7. Set **Interval in hours** and click **Save schedule**.

8. Click **Check schedule** and confirm it says *"Runs whether or not you are signed in"*.
   If it says *"Runs ONLY while you are signed in"*, close the app, reopen it as an
   administrator, and click **Save schedule** again — it upgrades the existing task.

---

## What each part of the app does

| Area | What it does |
|------|--------------|
| **Connection** | Where you enter your Hudu and Datto keys. **Remember me** saves them encrypted with Windows DPAPI under `%LOCALAPPDATA%\DATTO-BCDR-MAGIC-DASH\`. Keys never leave the machine. |
| **Company matching** | Pairs one Hudu company with one Datto BCDR client. At least one pair is required before syncing. |
| **Sync now** | Updates the Magic Dash tile and device assets for every saved pair. |
| **Sync timing** | **Stale backup threshold** (hours) decides when a backup is shown as old. **Display time zone** controls how times are shown on the tile. Click **Save sync settings** to apply. |
| **Hudu asset layout** | The layout device assets are created under. **Create and bind** makes a new one; **Repair and bind** adapts an existing one. |
| **Automatic sync** | Runs the sync on a schedule, every 1 to 48 hours. Needs **Remember me**. **Save schedule** creates it, **Check schedule** reports its status, **Disable** removes it. |
| **Magic Dash cleanup** | **Scan tiles** lists Datto BCDR tiles across Hudu. **Delete selected tile** removes one, after confirmation. |

---

## Running while signed out

For the dashboard to keep refreshing when nobody is at the computer, the scheduled task has
to run as **SYSTEM** — a Windows account that needs no one signed in. **Only an
administrator can create a task like that**, which is why running the app as administrator
matters.

**With administrator rights** — the sync runs whenever the PC is on. Signed in, signed out,
screen locked, different user logged in: it does not matter.

**Without administrator rights** — the app still creates a working schedule, but Windows
restricts it to running only while you personally are signed in. Sign out and the sync
stops until you sign back in.

To fix a schedule that is signed-in only, close the app, reopen it as an administrator, and
click **Save schedule** again. It upgrades the existing task in place; you do not need to
remove anything first.

### If you use a Microsoft Entra ID (Azure AD) account

This matters even more. For Entra ID accounts, Windows cannot run a scheduled task for a
signed-out user at all unless the task runs as SYSTEM. Without administrator rights, the
sync will only ever run while you are signed in.

### What it cannot do

The computer must be **powered on**. No scheduled task of any kind runs while a machine is
shut down, asleep, or hibernating. A run missed that way starts automatically once the PC
is back on.

---

## Logs

Every run writes its own log file here:

```
%LOCALAPPDATA%\DATTO-BCDR-MAGIC-DASH\logs
```

Copy that line exactly, paste it into the address bar of File Explorer, and press Enter —
Windows expands `%LOCALAPPDATA%` to your own account's local application data folder and
opens the logs folder directly.

That folder lives inside `AppData`, which Windows hides by default. Pasting the path is far
easier than trying to click your way to it.

File names say what ran:

| Name starts with | Written by |
|------------------|------------|
| `Gui-` | the application window, including each sign-in |
| `ScheduledSync-` | an automatic run from the schedule |
| `Bootstrap-` | start-up, before the main application loads |

Each log records when the run started, which account it ran under (including whether it was
SYSTEM), every Hudu and Datto call with its result and how long it took, every warning and
error, and a final line saying whether the run succeeded.

**Your API keys are never written to a log.** Keys and instance addresses are replaced with
`[REDACTED]`, and web addresses have their query text removed.

**Logs older than 20 days are deleted automatically** at the start of each run. There is
nothing to clean up by hand and the folder cannot grow out of control.

When the sync runs as SYSTEM, its log is still written to the folder belonging to the
person who set up the schedule — so it is where you would expect to find it.

---

## How backup health is decided

Datto assets that are **Archived**, **Paused**, or **Parked** are treated as intentionally
inactive. They do not count toward **Attention needed** on the tile. Genuine problems —
stale backups, appliance faults, unprotected volumes — are still reported as warnings.

The **Stale backup threshold** you set controls how old a backup must be before it counts
as stale.

---

## If something goes wrong

**The dashboard stopped updating.**
Open the newest `ScheduledSync-*` log in the logs folder. It names the cause directly: an
expired API key, an unreachable Hudu instance, or a schedule that only runs while signed
in. Also check the EXE is still where it was when you saved the schedule.

**Check schedule says "Runs ONLY while you are signed in".**
Close the app, reopen it as an administrator, click **Save schedule** again.

**"Access to the path ... is denied" or a complaint about the application data folder.**
Usually **Controlled folder access** (Windows Security → Virus & threat protection →
Ransomware protection). Allow `Datto-BCDR-MD.exe` through it, or install PowerShell 7
yourself from <https://aka.ms/powershell> beforehand.

**Save schedule failed.**
Make sure you are signed in as the same Windows user who created the task, and that
Task Scheduler is available on the machine.

**The sync takes a long time.**
That is normal on large fleets — time grows with the number of matched companies and
devices. Several minutes is not unusual.

---

## Upgrading

Replace `Datto-BCDR-MD.exe` with the new one, in the same folder. Your saved connection,
company matches, layout binding, and schedule are kept — they live under `%LOCALAPPDATA%`,
not next to the EXE.

If you replace the EXE but keep it at the same path, the existing schedule keeps working.
If you move it, open the app and click **Save schedule** again so the task points at the
new location.
