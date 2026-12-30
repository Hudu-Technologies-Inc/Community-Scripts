# Axcient Magic Dash

This tool copies Axcient x360Recover backup health into **Hudu**. Each matched company gets a
**Magic Dash** tile showing backup status at a glance, plus optional **device assets** with
per-machine backup detail.

---

## Read this first

**Run the application as administrator if you want the sync to run while you are signed out,
the screen is locked, or nobody is logged in.**

Right-click `Axcient-Magic-Dash.exe` → **Run as administrator**, then save your schedule. Do
that once and the sync keeps running whenever the PC is powered on.

If you skip this, everything still works — but Windows will only let the sync run **while you
are signed in**. That is the single most common reason a dashboard silently goes stale for
weeks. The app tells you which mode you are in: click **Check schedule** and it says either
*"Runs as SYSTEM, so it syncs whenever the PC is on"* or *"Runs only while you are signed in"*.

See [Running while signed out](#running-while-signed-out) for the full explanation.

---

## What you need

- **Windows 10 or later**, or Windows Server with Desktop Experience.
- **Internet access** to Hudu, Axcient, and GitHub.
- **PowerShell 7.5 or later.** If it is already installed, the app uses it and downloads
  nothing. If it is missing, the app tells you and gives you the command. Installing it
  yourself first from <https://aka.ms/powershell> skips this step entirely.
- **A Hudu API key**, from an account that can read and write companies, Magic Dash tiles, and
  assets — plus your Hudu address, for example `https://your-hudu.example.com`.
- **An Axcient x360Recover API key.**
- **Administrator rights**, if you want automatic sync to run while signed out.

Works with any Hudu instance — you enter your own address and keys. The EXE contains no API
keys and no customer data.

### Where to put the EXE

Put it somewhere permanent and local, such as `C:\Tools\` or `C:\ProgramData\Axcient-MD\`.

The scheduled task records the exact path of the EXE. If the file later moves, gets deleted, or
stops being available, the task fails quietly and the dashboard stops updating.

**Avoid OneDrive, Desktop, and Downloads.** A OneDrive folder is the worst case: Files
On-Demand can make the EXE unavailable on disk even though it still appears in Explorer, and
the scheduled task then fails every time with nothing obvious to see.

The first time you open it, Windows may show **"Windows protected your PC"**, because the app
is not code-signed. Click **More info**, then **Run anyway**.

---

## First-time setup

1. **Right-click `Axcient-Magic-Dash.exe` → Run as administrator.**
   (A normal double-click is fine if you do not need the sync to run while signed out.)

2. Enter your **Hudu URL**, **Hudu API key**, and **Axcient API key**. Tick **Remember me on
   this Windows computer** — this is required for automatic sync.

3. Click **Connect** and wait for the main window.

4. Under **Hudu asset layout**, either type a name such as `Axcient Devices` and click
   **Create and bind**, or click **Load layouts**, pick an existing one, and click **Repair and
   bind**. The app adds the fields it needs if the layout does not have them.

5. Under **Company matching**, select one Hudu company and one Axcient client, then click
   **Match selected**. Repeat for each customer. One Hudu company pairs with one Axcient
   client.

6. Click **Sync now** and confirm. Open that company in Hudu — the **Axcient X360Recover**
   Magic Dash tile should be there.

7. Set **Interval in hours** and click **Save schedule**.

8. Click **Check schedule** and confirm it says *"Runs as SYSTEM, so it syncs whenever the PC
   is on"*. If it says *"Runs only while you are signed in"*, close the app, reopen it as an
   administrator, and click **Save schedule** again — it upgrades the existing task.

---

## What each part of the app does

| Area | What it does |
|------|--------------|
| **Connection** | Where you enter your Hudu and Axcient keys. **Remember me** saves them encrypted with Windows DPAPI under `%LOCALAPPDATA%\AXCIENT-MAGIC-DASH\`. Keys never leave the machine. |
| **Company matching** | Pairs one Hudu company with one Axcient client. At least one pair is required before syncing. |
| **Sync now** | Updates the Magic Dash tile and device assets for every saved pair. |
| **Archive retired managed device assets** | Tick this before **Sync now** to archive Hudu assets for devices Axcient no longer reports. Off by default, and only ever applies to assets this app created. |
| **Hudu asset layout** | The layout device assets are created under. **Create and bind** makes a new one; **Repair and bind** adapts an existing one. |
| **Automatic sync** | Runs the sync on a schedule, every 1 to 48 hours. Needs **Remember me**. **Save schedule** creates it, **Check schedule** reports its status, **Disable** removes it. |
| **Magic Dash cleanup** | **Scan tiles** lists Axcient tiles across Hudu, showing company, title, ID, and whether this app owns it. **Delete selected tile** removes one, after confirmation. |

---

## Running while signed out

For the dashboard to keep refreshing when nobody is at the computer, the scheduled task has to
run as **SYSTEM** — a Windows account that needs no one signed in. **Only an administrator can
create a task like that**, which is why running the app as administrator matters.

**With administrator rights** — the sync runs whenever the PC is on. Signed in, signed out,
screen locked, different user logged in: it does not matter.

**Without administrator rights** — the app still creates a working schedule, but Windows
restricts it to running only while you personally are signed in. Sign out and the sync stops
until you sign back in.

To fix a schedule that is signed-in only, close the app, reopen it as an administrator, and
click **Save schedule** again. It upgrades the existing task in place; you do not need to
remove anything first. The app also offers to restart itself as administrator when you click
**Save schedule** without it.

### If you use a Microsoft Entra ID (Azure AD) account

This matters even more. For Entra ID accounts, Windows cannot run a scheduled task for a
signed-out user at all unless the task runs as SYSTEM. Worse, it accepts the non-administrator
version without complaint and then silently skips every run — the task looks perfectly healthy
in Task Scheduler and never syncs. Without administrator rights, the sync will only ever run
while you are signed in.

### What it cannot do

The computer must be **powered on**. No scheduled task of any kind runs while a machine is shut
down, asleep, or hibernating. A run missed that way starts automatically once the PC is back on.

---

## Logs

Every run writes its own log file here:

```
%LOCALAPPDATA%\AXCIENT-MAGIC-DASH\logs
```

Copy that line exactly, paste it into the address bar of File Explorer, and press Enter —
Windows expands `%LOCALAPPDATA%` to your own account's local application data folder and opens
the logs folder directly.

That folder lives inside `AppData`, which Windows hides by default. Pasting the path is far
easier than trying to click your way to it.

File names say what ran:

| Name contains | Written by |
|---------------|------------|
| `-gui-` | the application window, including each sign-in |
| `-scheduled-` | an automatic run from the schedule |
| `-sync-` | a manual sync |

Each log records when the run started, which account it ran under (including whether it was
SYSTEM), every Hudu and Axcient call with its result, every warning and error, and a final line
saying whether the run succeeded.

**Your API keys are never written to a log.** Keys and instance addresses are replaced before
anything is written.

**Logs older than 20 days are deleted automatically** at the start of each run. There is
nothing to clean up by hand and the folder cannot grow out of control.

When the sync runs as SYSTEM, its log is still written to the folder belonging to the person
who set up the schedule — so it is where you would expect to find it.

---

## How backup health is decided

Axcient devices that are **archived**, **parked**, or **paused** are treated as intentionally
inactive. They are counted separately and never turn a tile red, because no backup is expected
from them. Genuine problems — stale backups, appliance faults, failed jobs — are still reported.

The tile colour means:

| Colour | Meaning |
|--------|---------|
| Green | Everything expected to be backing up is healthy |
| Red | A device, backup job, or appliance that should be backing up is genuinely unhealthy |
| White | Warnings, incomplete health data, or no active protected devices |

The **stale backup threshold** controls how old a recovery point must be before it counts as
stale. Each backup job is also checked against its own Axcient protection policy where one is
published.

---

## If something goes wrong

**The dashboard stopped updating.**
Open the newest `-scheduled-` log in the logs folder. It names the cause directly: an expired
API key, an unreachable Hudu instance, or a schedule that only runs while signed in. Also check
the EXE is still where it was when you saved the schedule.

**Check schedule says "Runs only while you are signed in".**
Close the app, reopen it as an administrator, click **Save schedule** again.

**"Windows protected your PC" on first run.**
Expected — the app is not code-signed. Click **More info**, then **Run anyway**.

**It says PowerShell 7 is missing.**
Install it once from <https://aka.ms/powershell>, or run
`winget install --id Microsoft.PowerShell --source winget`, then reopen the app.

**"Access to the path ... is denied" or a complaint about the application data folder.**
Usually **Controlled folder access** (Windows Security → Virus & threat protection →
Ransomware protection). Allow `Axcient-Magic-Dash.exe` through it.

**Save schedule failed.**
Make sure you are signed in as the same Windows user who created the task, and that Task
Scheduler is available on the machine.

**Connection failed.**
Check the instance address, check the API key is correct and has write access, and check the
machine can reach your Hudu instance.

**The sync takes a long time.**
That is normal on large fleets — time grows with the number of matched companies and devices.
Several minutes is not unusual.

---

## Upgrading

Replace `Axcient-Magic-Dash.exe` with the new one, in the same folder. Your saved connection,
company matches, layout binding, and schedule are kept — they live under `%LOCALAPPDATA%`, not
next to the EXE.

If you replace the EXE but keep it at the same path, the existing schedule keeps working. If
you move it, open the app and click **Save schedule** again so the task points at the new
location.
