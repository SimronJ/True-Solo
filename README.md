# True Solo for Windows

Compare your League of Legends Solo/Duo rank with a personal performance simulation. Explore your last 100 eligible matches, see how you did against your role opponent, and inspect the numbers behind each game.

![how it looks](https://github.com/SimronJ/True-Solo/blob/main/Screenshot%202026-12-18%20010538.png)

<!-- true-solo-download:start -->
**[Download TrueSolo.exe for Windows x64](https://github.com/SimronJ/True-Solo/releases/latest/download/TrueSolo.exe)**

Standalone · No Node.js installation required · [Release notes](https://github.com/SimronJ/True-Solo/releases/latest) · [SHA-256 checksum](https://github.com/SimronJ/True-Solo/releases/latest/download/TrueSolo.exe.sha256)
<!-- true-solo-download:end -->

## Get started

1. Download **TrueSolo.exe** from the latest release and run it. Keep the console window open.
2. The dashboard opens in your default browser. If it doesn't, visit [the local dashboard](http://127.0.0.1:47324/).
3. Select your League server, enter your full Riot ID including the tag, and click **View stats**.
4. Sign in to the [Riot Developer Portal](https://developer.riotgames.com/) to get your own development key. Paste it **only into the local dashboard** and select **Connect to Riot**.
5. Allow a few minutes for the first sync. If you already have a backup, select the matching player and region, use **Import JSON**, then refresh.

Close the console window to stop True Solo and clear the session key. Closing a browser tab alone leaves the app running. Development keys [expire after 24 hours](https://developer.riotgames.com/docs/portal).

## Read your results

| Feature | What it shows |
| --- | --- |
| **Comparison** | Your simulated rating and division alongside Riot’s official rank and LP |
| **Riot log** | Match results, role comparisons and official rank snapshots captured during sync |
| **Beat role opponent?** | Hover, tap or focus on a verdict to see the most important differences |
| **Chart & calculation** | Select any game to see the impact calculation, stat weights and simulated rating change |
| **Start fresh** | Start a new tracking period at the latest saved rank. Switch to **All games** to see earlier records |

### What the rating means

True Solo estimates individual performance using a weighted comparison with your opposing player in the same role. The model considers gold, deaths, farm, vision, damage and other available statistics. The weights vary with role and some champion playstyles.

The simulation starts from a saved rank converted to points. It adds one quarter of each game's impact score, with a minimum rating of zero. For example, +40 impact adds 10 points even in a loss. A −20 impact game subtracts 5 points even in a win. The **Last 100 games** view replays a rolling window. **All games** uses all saved eligible matches.

**This is an experimental model.** It cannot reveal Riot’s hidden MMR, establish a deserved rank or assign blame for a match. The starting rank is a hypothetical baseline for older games. Gold dots on the chart show only rank snapshots recorded at sync time.

## Supported regions

NA, BR, LAN, LAS, EUW, EUNE, TR, RU, ME, KR, JP, OCE, SEA, TW and VN. Choose SEA for Singapore, Malaysia, Indonesia, Thailand and the Philippines. Select your actual server even if your Riot ID tag looks like a different region.

## Updates and backups

To update, close the previous version and download the latest **TrueSolo.exe**. No uninstall is required. Player files live separately in `%LOCALAPPDATA%\TrueSolo`. The browser stores recent searches and tracking dates.

- **Download JSON** saves a portable player log. Keep it private, since it contains your Riot ID, region and match statistics.
- **Import JSON** merges a trusted backup by match ID. Existing matches are kept. Refresh to fetch missing games.
- On another computer, run the EXE, select the same player and region, import your backup and connect using your own key. Browser-specific tracking dates do not transfer.

## Verify your download

The current Windows build is unsigned. Windows may show an unknown-publisher warning. Verify the repository and compare the SHA-256 hash with **TrueSolo.exe.sha256** under the same release before running the program.

In PowerShell, open the download folder and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\TrueSolo.exe
```

If the hash differs, do not run the file. A matching hash checks file integrity and does not establish publisher identity.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Browser didn't open | Keep the console open and visit http://127.0.0.1:47324/ |
| Port 47324 is busy | Close any other True Solo instance before restarting |
| Riot denied access | Check the failed lookup and key expiration in the Developer Portal |
| Import stopped | Wait for the API cooldown, then refresh to resume from saved records |
| Missing games | Check your server and history filter. Remakes and early surrenders are excluded |
| No live data | Select your player and import a saved JSON file for offline review |

Never share your API key, upload your match backups to GitHub or include credentials in issue reports.

## Project status

This local research build has no confirmed Riot distribution approval. [Riot’s League developer policies](https://developer.riotgames.com/docs/lol) prohibit alternative MMR calculators. Running locally and supplying individual keys do not establish an exemption.

True Solo is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
