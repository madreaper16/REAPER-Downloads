# REAPER privacy notice

This notice applies to REAPER public previews 0.4.6 through 0.4.10 by MadReaper16.

## Data on your PC

REAPER keeps its library database on your PC. It can contain settings, scan folders, game titles and launch paths, collections, favorites, and local activity history. A library carried over from another build can also contain previously imported Steam titles or catalog matches. You can turn off local play-session tracking or clear local activity in Settings.

Support drafts are kept on this PC. Contact drafts save as you type. Problem-report drafts save when you choose **Save Draft**. You can discard either draft. Portable backups contain the local library and settings, including any saved scan folders, launch paths, and local activity. REAPER writes exports to the location you choose and creates a local safety backup before replacing your library during a restore. Portable backups exclude credentials and support drafts.

## Connections outside REAPER

- **Storefronts.** Discovery reads local installation information. When you open a game through a storefront, REAPER passes the launch target to the installed client. That client handles its own sign-in, updates, and network activity.
- **Steam.** Public previews have Steam account lookups and Steam stats disabled. If an earlier REAPER build saved Steam credentials, they may remain in Windows Credential Manager until you choose **Forget Steam credentials**.
- **IGDB catalog and artwork.** Search IGDB sends one title. Find missing covers sends unmatched titles one at a time, including uninstalled games. By default REAPER sends the title and search mode to its Cloudflare Worker, which sees the connection IP for rate limiting, requests results from IGDB and temporarily caches searches and results. If you select your own Twitch application, searches go directly to IGDB with your Client ID and app token. REAPER sends a supplied Client Secret directly to Twitch to obtain a token. The desktop app keeps that token in memory until disconnect or exit. Credentials are excluded from the library and backups. Manual selections and unique exact matches with artwork save the catalog ID, title, synopsis, release date and cover reference locally and in portable backups. IGDB’s image host receives cover requests and your IP address. Clear a match in game Details to remove it from the library.
- **Installation and updates.** If Windows WebView2 is missing, the installer can download the runtime bootstrapper from Microsoft. Starting in 0.4.9, REAPER requests a public update file from GitHub at startup and when you choose **Check for updates**. You can turn off startup checks in About REAPER. GitHub receives normal connection information such as your IP address. REAPER does not send your library, credentials, or settings. REAPER downloads the installer from GitHub when you choose **Download and install**. [Microsoft WebView2 distribution](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)
- **Support.** You can review, copy, save, or open an email draft for a message or report. You choose whether to include the REAPER version and Windows build number. Your email service handles the message if you send it, and MadReaper16 receives it. REAPER opens the GitHub issue tracker without attaching or passing your report text. If you post a public issue, anyone may be able to read what you share. Leave credentials and private paths out of support submissions.
- **Voluntary tips.** Starting in 0.4.8, choosing Support REAPER opens Ko-fi in your browser. Ko-fi and its payment provider handle any payment. REAPER records no clicks, payment details, or tip history.

REAPER does not run analytics or require a REAPER account for the local launcher. External providers apply their own privacy terms. Questions about REAPER’s handling of data can go to madreaper016@gmail.com.
