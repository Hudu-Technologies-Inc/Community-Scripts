# CWPSA2HuduMD

Shows each client's open ConnectWise Manage service tickets as a Magic Dash tile on the matching Hudu company page. The app only reads from ConnectWise; it never creates or changes tickets.

## What you need

- Windows 10 or 11, or Windows Server 2019 or later.
- PowerShell 7. If it is missing, the app tries to install it with winget; otherwise install it from https://aka.ms/powershell.
- Internet access to your Hudu site, your ConnectWise API host, `github.com` and `codeload.github.com`. On every run the app checks the official Hudu Technologies HuduAPI module (https://github.com/Hudu-Technologies-Inc/HuduAPI) and installs the latest version when it changes.
- A Hudu API key that can read companies and assets and write Magic Dash items.
- A ConnectWise Manage API member (public and private key) with the security role below, your ConnectWise company ID, and a ConnectWise developer client ID.

## ConnectWise Manage API member permissions

The ConnectWise public and private keys must come from an API member whose security role matches Hudu's native ConnectWise PSA integration. If you already created that role and API member for Hudu, you can reuse those keys. Full setup steps are in [ConnectWise PSA](https://support.hudu.com/hc/en-us/articles/39245909704983-ConnectWise-PSA).

1. In ConnectWise Manage, go to **System → Security Roles** and create a role (or open the role you already use for Hudu).
2. Expand every heading under **Security Modules for Role** and set these levels:

| **Companies** | **Add Level** | **Edit Level** | **Delete Level** | **Inquire Level** |
| --- | --- | --- | --- | --- |
| Company maintenance | All | All | None | All |
| Configuration-display passwords | None | None | None | All |
| Configurations | All | All | None | All |
| Contacts | All | All | None | All |

| **Service Desk** | **Add Level** | **Edit Level** | **Delete Level** | **Inquire Level** |
| --- | --- | --- | --- | --- |
| Service tickets | None | None | None | All |

| **System** | **Add Level** | **Edit Level** | **Delete Level** | **Inquire Level** |
| --- | --- | --- | --- | --- |
| API reports | All | All | None | All |
| Member Maintenance | None | None | None | All |
| Table setup | None | None | None | All |

| **Finance** | **Add Level** | **Edit Level** | **Delete Level** | **Inquire Level** |
| --- | --- | --- | --- | --- |
| Agreements | None | None | None | All |

3. Save the role.
4. Go to **System → Members → API Members** and add an API member that uses this role. Use license class **API**. Hudu recommends the highest access level (for example Level 1 / Corporate).
5. On that API member, create an API key. Save the public key and private key. ConnectWise shows the private key only once.
6. You also need a ConnectWise developer **client ID**. Register a private integration at https://developer.connectwise.com and copy the client ID.

This app only reads ConnectWise. It does not create or change tickets, companies, configurations, or contacts. The Add and Edit levels above match the Hudu guide so one API member works for both.

## Getting started

1. Unzip the download into any folder you can write to and run `CWPSA2HuduMD.exe`.

   Because the file came from the internet and is not code-signed, Windows may stop it the first time. You may see **"Windows protected your PC"** (choose **More info**, then **Run anyway**), or **"Open File - Security Warning"** (choose **Run**). To avoid both, right-click the downloaded **ZIP** before extracting, choose **Properties**, tick **Unblock**, click **OK**, and then extract it. If the app appears to do nothing at all when you double-click it, that is this block: unblock the ZIP and extract it again.
2. **Connect tab.** Enter your Hudu URL and API key, the ConnectWise API URL (for cloud, just `na.myconnectwise.net`, `eu.myconnectwise.net` and so on), company ID, public key, private key and client ID. Tick **Remember credentials on this PC** if you want them saved, which scheduled sync needs. Click **Test connection and continue**.
3. **Companies tab.** The lists load automatically. Type in a filter box to find a company, select one ConnectWise company on the left and its Hudu company on the right, then click **Match selected**. Repeat for each client. Matching a Hudu company again replaces its earlier pair.
4. **Tile options tab.** Optionally limit boards, pick a ticket filter preset or write your own, set how many tickets each tile lists, set the overdue warning and danger levels, and choose the table columns.
5. **Sync tab.** Leave **Dry run** ticked and click **Run sync** to preview. Then untick **Dry run**, click **Run sync**, confirm, and check the tiles in Hudu.

You can go back to the Connect tab at any time. Changing any credential locks the other tabs until you click **Test connection and continue** again. Clearing a key field and testing removes that saved key.

## Tile options

- **Board names.** Comma-separated ConnectWise board names, for example `Help Desk, Network Operations`. Leave empty for every board. A sync warns about any board name it cannot find.
- **Ticket conditions.** Choose a preset or type a ConnectWise API condition such as `status/name = 'New'`. Only open tickets are shown unless your query mentions `closedFlag` itself. Date helpers `[today]`, `[today+7]` and `[today-30]` are supported. The About tab's **Ticket filters** page lists every field and preset.
- **Max tickets per company.** 1 to 1000, default 50. The tile lists overdue tickets first, then the earliest due, then the oldest. The heading always counts every matching ticket, whatever the cap. A few dozen rows read best on a company page.
- **Warning overdue threshold.** This many overdue tickets switches the tile heading to "N / M Tickets Overdue" and turns the Overdue counter yellow. 0 turns it off.
- **Danger overdue threshold.** This many overdue tickets turns the whole tile red. 0 turns it off. Hudu tiles can only be neutral or red.
- **Tile table columns.** Ticket and Summary are always shown; Board, Status, Priority, Owner, Age, Due and Configurations are optional.

## Unmatching a company

On the Companies tab, select one or more saved pairs (Ctrl+click or Shift+click) and click **Unmatch selected**. The pair is removed and its Magic Dash tile is deleted from Hudu.

## Scheduled sync

On the Sync tab, tick **Enable scheduled sync**, choose **Once per day** at a time or **Repeat every** N minutes (1 to 1440), and click **Save / update schedule**. This creates the Windows scheduled task `CWPSA2HuduMD-Sync`, which runs `CWPSA2HuduMD.exe -Sync -Silent`. **Remember credentials on this PC** must be ticked.

The task runs as **SYSTEM**, so it syncs whenever the PC is on — signed in, signed out, or at the lock screen — on any kind of Windows account. SYSTEM has no profile of its own, so the task is given the path to your settings file and the ID of your Windows account, and reads your saved settings and keys with those. Neither value is a secret; no Windows password is stored.

- Windows only lets an administrator create or change such a task, so **Save / update schedule** and **Remove schedule** each ask for approval once. Decline, and the schedule is saved to run only while you are signed in instead.
- For the same reason, the task cannot be changed or deleted without that approval. If the Sync tab reports that the task **needs administrator**, that is what it means — the task exists and is running.
- **Run scheduled task now** starts the task immediately so you can check it works.
- To stop scheduled sync, untick the box and click **Save / update schedule**, or click **Remove schedule**.
- The result of the last background run (time, tiles, tickets and any errors) is shown under **Scheduled task details** on the Sync tab.
- A run missed because the PC was off starts when it is back on. Nothing runs while the PC is powered off.
- If you move the exe to another folder, open it once and save the schedule again so the task points at the new location.

## Command line

```
CWPSA2HuduMD.exe -Sync -Silent            Sync using the saved settings
CWPSA2HuduMD.exe -Sync -Silent -DryRun    Preview only, writes nothing to Hudu
CWPSA2HuduMD.exe -TestConnectionOnly -Silent   Check the saved credentials only
```

| Exit code | Meaning |
| --- | --- |
| 0 | Finished with no errors |
| 1 | Failed, or one or more companies reported an error |
| 2 | No saved company pairs, so there was nothing to sync |

Each `-Sync` run writes its outcome to `%APPDATA%\HuduPSAMagicDash\last-sync.json`.

## Where things are stored

- Settings and company pairs: `%APPDATA%\HuduPSAMagicDash\settings.json`, separate for each Windows user. Saved keys are encrypted with Windows DPAPI machine scope, and the file's permissions allow only you and SYSTEM to read it. Machine scope is what lets the scheduled sync run while you are signed out; the trade-off is that a local administrator, or anything running as SYSTEM on this PC, can decrypt the keys. Anyone on another machine cannot.
- PowerShell 7 runner and HuduAPI module cache: `%LOCALAPPDATA%\HuduPSAMagicDash\`.
- Nothing is written next to the exe, so it can live in any folder.

## Troubleshooting

| Problem | Likely cause | What to do |
| --- | --- | --- |
| "Fill in: ..." on the Connect tab | A field is empty | Fill in the fields it names, then test again |
| Hudu 401 or "Bad credentials" | Wrong or revoked Hudu API key | Create a key under Hudu Admin > API Keys and paste it again |
| "not with Hudu API data" | The Hudu URL points somewhere other than your Hudu site | Use the address you sign in to Hudu with, for example `https://yourcompany.huducloud.com` |
| ConnectWise 401 | Wrong keys, company ID or client ID | Check the API member keys, company ID and client ID |
| ConnectWise 403, or companies, boards or tickets fail to load | The API member's security role is missing a required inquire level | Give the member the same security role as Hudu's ConnectWise PSA integration (see ConnectWise Manage API member permissions) |
| "Hudu did not accept the Magic Dash update" | The Hudu API key cannot create Magic Dash items | Check the key's permissions in Hudu Admin > API Keys |
| "No saved company pairs" | No companies matched yet | Match companies on the Companies tab |
| Saved pairs skipped | A company was renamed or removed | Click **Refresh lists** and match it again |
| A tile shows no tickets | Filters too strict, or a board name is misspelled | Check the sync result for a board warning; loosen the conditions or boards |
| Scheduled sync does nothing | Credentials not remembered, or the PC was off | Tick **Remember credentials on this PC**, test the connection, and check **Scheduled task details** |
| Nothing happens when you double-click the exe | Windows is blocking a file downloaded from the internet | Right-click the ZIP, **Properties**, tick **Unblock**, **OK**, then extract it again |
| Settings were reset after a crash or full disk | `settings.json` could not be read | The old file is kept as `settings.json.corrupt-<time>.bak`; re-enter credentials and match companies again |
| "Could not check https://github.com/Hudu-Technologies-Inc/HuduAPI for the latest HuduAPI" | No route to GitHub (offline, proxy or firewall) | Allow `github.com` and `codeload.github.com`. The app will not run on an unverified module, so it stops until GitHub is reachable; the next scheduled run tries again |

## Limits

- ConnectWise Manage only.
- Read-only against ConnectWise.
- Only matched company pairs get a tile.
- The exe is not code-signed, so SmartScreen may warn the first time.
