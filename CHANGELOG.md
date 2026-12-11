# Changelog

All notable changes to SpoolRSS (called Feedster before 2.0.0) are listed here, newest first. Version numbers follow [semantic versioning](https://semver.org/). The section for a version becomes its GitHub release notes.

## [Unreleased]

## [2.2.1] - 2026-12-10

### Fixed

- Refreshing all feeds yourself (a refresh button or **r**) now tries feeds showing an error again straight away, so errors such as "fetch failed" clear once the site is back. Scheduled refreshes still give failing feeds a rest before trying them again.

## [2.2.0] - 2026-12-02

### Added

- A refresh button on the **Subscriptions** heading refreshes all your feeds at once, and each folder's menu has **Refresh folder**.

## [2.1.2] - 2026-11-14

### Security

- Feeds are parsed with fast-xml-parser 5, which fixes a way for a feed to make parsing very slow.
- The Windows app downloads updates only from github.com and GitHub's own download hosts, not from other githubusercontent.com hosts, where anyone can publish files.
- The Windows app warns when other accounts on the computer can change its folder (for example when it's straight under C:\), since they could then change what SpoolRSS runs.
- Turning off "Run as a Windows service" removes any links in the SpoolRSS folder before giving it back, so the administrator step can only change that folder.

## [2.1.1] - 2026-11-08

### Added

- The Windows app's tray menu has **Settings…** (port, network access, password, how often feeds are checked, how long read articles are kept), **Restart** and **Exit** (which replaces Quit). The README shows the menu and the settings window.

## [2.1.0] - 2026-11-08

### Added

- **SpoolRSS for Windows**: a portable app, nothing to install. Unzip it and run SpoolRSS.exe; it runs in the tray and opens in your browser, and the browser extension connects to it. It can start with Windows or run as a Windows service, and it updates itself from within SpoolRSS (**Update now**). Download SpoolRSS-windows.zip from the release.
- The `HOST` setting chooses the address SpoolRSS listens on. Listening on `127.0.0.1` only, SpoolRSS also refuses requests addressed to other hostnames, so a web page can't reach it through DNS rebinding.

### Changed

- Refresh, Mark all read and More are now labelled buttons, centered above the article list, with Mark all read highlighted.
- A shorter README, with just what you need to install and use SpoolRSS.

## [2.0.2] - 2026-11-08

### Fixed

- Old articles no longer come back unread. Read articles past the retention window (90 days by default) were deleted even when their feed still listed them, so the next refresh added them again as new. Articles are now kept for as long as their feed lists them. Ones already deleted come back unread one last time.

## [2.0.1] - 2026-11-08

### Changed

- The browser extension's store description and screenshots describe it as working with SpoolRSS and other self-hosted feed readers, instead of listing them by name, which the Chrome Web Store counts as keyword spam. The supported readers are unchanged and listed in its settings.

## [2.0.0] - 2026-11-08

Feedster is now **SpoolRSS**. Existing installs carry on with their data, settings and sign-ins; see [Updating from Feedster](https://github.com/tet0r/spoolrss#updating-from-feedster).

### Changed

- The new name everywhere: the app, the browser extension, the Docker image (`ghcr.io/tet0r/spoolrss`) and the GitHub repository (`tet0r/spoolrss`). The old image name keeps receiving updates for now.
- On first start, the database `feedster.db` is renamed to `spoolrss.db` in the same folder. The `FEEDSTER_` settings still work alongside the new `SPOOLRSS_` names, and nobody is signed out.
- The classic layout is the default. If you picked a layout before, SpoolRSS keeps it.

### Added

- Hide a feed from **All articles**: in the feed's menu, choose **Hide from All articles**. Its articles leave All articles and its unread count (including the count in the tab title), and stay in the feed's own view, its folder and reading apps. Hidden feeds are shown in italics with ⊘ in the sidebar.
- The browser extension works with other feed readers too: FreshRSS, Miniflux, Tiny Tiny RSS, Nextcloud News, and readers with a Google Reader or Fever API. Choose yours in the extension's settings.
- The extension finds the feeds on the page you're viewing. Click its button to see them under "Feeds on this page" and subscribe in one click (or copy the address, for Fever readers). This adds the `activeTab` permission, which browsers grant without asking: the extension can look at a page only when you click its button there.

## [1.6.0] - 2026-11-07

### Added

- A classic layout in the style of the old Google Reader, next to List and Cards above the article list. Each article is one line (star, feed, headline and the start of its text, date), and clicking it opens the article in place under the line. `j` and `k` open the next or previous article, `n` and `p` move without opening, and `o` or `Enter` opens or closes the current one.

### Changed

- The browser extension is on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/feedster/). Settings → Browser extension links to it.
- The Firefox extension declares Firefox for Android 142 as its minimum, which Mozilla's checks asked for. Desktop Firefox still needs 140. This release sends the extension to both stores.

## [1.5.1] - 2026-11-05

### Changed

- A release only sends the browser extension to the stores when the extension itself changed. This one doesn't, so the stores keep 1.5.0.
- Article thumbnails in the list are on the left of the headline and summary instead of the right.

## [1.5.0] - 2026-11-04

### Added

- The browser extension's count updates within a couple of seconds when you mark articles read (one, several, or all) or star them in Feedster, instead of at its next timed check. On the connected Feedster's pages only, a small script passes on Feedster's "something changed" signal. This adds the `scripting` permission, which browsers grant without asking.

### Security

- Article, site and image links from feeds must be web addresses (http or https). A feed could previously give an article a `javascript:` link that ran inside Feedster when you clicked the title. Links already stored are checked in the page too.
- Changes through Feedster's API need a header that only Feedster's own page sends, so another site can't make changes through a signed-in browser.
- Feedster's pages send a Content Security Policy (scripts only from Feedster, no framing by other sites), `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`.
- After 10 wrong passwords in 15 minutes, sign-in from that address pauses for the rest of the 15 minutes. This covers the web sign-in, reading apps and the Fever API.
- The sign-in cookie is keyed with a random secret stored in the database, so a copied cookie can't be used to work out the password, and it is marked `Secure` when Feedster is reached over HTTPS. Everyone is signed out once by this update.
- Fetching icons and full articles follows redirects one hop at a time, checking each for local-network addresses, and the check now covers every way of writing those addresses (such as `[::ffff:7f00:1]` for 127.0.0.1) and more reserved ranges.

### Changed

- The browser extension is on the Chrome Web Store. Settings → Browser extension links to the listing for Chrome and Edge, and the README covers Firefox until its listing is approved.

## [1.4.1] - 2026-11-03

### Changed

- Releases attach a separate extension package for each store: `feedster-chrome.zip` (Chrome Web Store, Edge and other Chromium browsers) and `feedster-firefox.zip` (Firefox Add-ons), each with only its own browser's settings, so neither browser warns about the other's. `feedster-extension.zip` still loads in both for developer-mode installs. `node scripts/package-extension.mjs` builds all three.

## [1.4.0] - 2026-11-03

### Added

- A Feedster browser extension for Chrome, Edge and Firefox. The toolbar icon shows your unread count, checked every 1 to 60 minutes. Clicking it shows your latest unread articles and an Open Feedster button that switches to an open Feedster tab or opens one. It signs in with the Reading apps username and app password, keeps only the sign-in token, and asks for access to your Feedster address only. A grey "!" on the icon explains when Feedster can't be reached or the sign-in needs renewing. Each release includes it as `feedster-extension.zip`; Settings → Browser extension links to the latest one.
- Releases also submit the extension to Firefox Add-ons and the Chrome Web Store once their API keys are set up ([store/SUBMITTING.md](store/SUBMITTING.md)), and a [privacy policy](PRIVACY.md) covers the extension and Feedster.

## [1.3.0] - 2026-11-03

### Added

- Full articles in the reading pane. When a feed only gives a summary, Feedster fetches the article's page and shows the main text, extracted with Readability (the engine behind Firefox's Reader View). A "Full article" button (or `f`) switches between the full article and the feed's text, and the choice is remembered per feed. Fetched articles are kept, so each page is only downloaded once.
- Subscribe from your browser: Feedster accepts the "subscribe in reader" links that extensions such as RSSHub Radar make (in the FreshRSS, Miniflux and Inoreader formats), and Settings has a bookmarklet for any browser. Both open the Add subscription dialog to confirm; nothing is subscribed without you. A subscribe link opened while signed out picks up again after you sign in.
- The README recommends free apps and extensions to use with Feedster: Capy Reader, Read You and FeedMe on Android; NetNewsWire and Fiery Feeds on iPhone and iPad; RSSHub Radar for Chrome and Firefox.
- Drag the dividers between the sidebar, the article list and the reading pane to resize them. Widths are remembered; double-click a divider to reset it, or use the arrow keys on a focused divider.

### Fixed

- Titles that feeds escape twice now read normally ("Jar Opener & Twist", "Women's") instead of showing `&amp;` and `&#039;`. Titles already stored are cleaned up once on upgrade.
- Feeds behind bot protection such as Cloudflare (for example Techbargains) are handled gently. A bot check is reported in plain words instead of "HTTP 403", and a failing feed is retried less and less often (doubling from one refresh interval, or from an hour after a bot check or rate limit, up to a day, honoring Retry-After) instead of every 15 minutes, which kept such sites refusing. Settings → Feed health shows when it will be tried next.
- Subscribing by website address checks candidate feed addresses three at a time and stops as soon as the site shows a bot check, rather than sending a burst of requests.
- Icon lookups stop at the first bot check and wait a day before asking that site again.

## [1.2.0] - 2026-11-03

### Added

- Feed icons are looked up on the server: the feed's own image first (when it is roughly square, not a wide banner), then the icons the website declares in its HTML, then `/favicon.ico`. Each candidate must really be an image, so HTML error pages and 1x1 tracking pixels are skipped. Only when nothing usable is found does the sidebar show the feed's first letter.
- Icons are stored in the database and served by Feedster, so they load instantly and your browser no longer contacts every site. Fever apps receive them too.
- Icons are checked again every 30 days; a site with no icon is checked again after 3 days, and one that didn't respond within the hour.

## [1.1.1] - 2026-11-03

### Fixed

- Subscribing by website address finds many more feeds. Feedster now tries addresses relative to the page you entered (such as reddit's `/r/name/.rss` and Medium's `/@name/feed`), keeps looking when a site refuses its homepage to feed readers, and knows where MLB, ESPN, BBC, CNN and The New York Times keep feeds they don't link to. Candidate addresses are checked in parallel, so discovery is faster too.
- Clearer messages when a site blocks feed readers or has no feed, suggesting to paste the feed's address directly.
- Article pictures from feeds that use a plain `<image>` or `<itunes:image>` tag, such as MLB's, now show.
- Articles from headline-only feeds show a link to the full article instead of an empty page.
- The database waits briefly for a lock instead of failing with "database is locked".

## [1.1.0] - 2026-11-03

### Added

- Sync with reading apps and browser extensions. Feedster now speaks the Google Reader API (the one FreshRSS and Miniflux offer) at `/api/greader.php` and the Fever API at `/api/fever.php`, so apps such as Reeder, NetNewsWire, ReadKit, FeedMe, Fluent Reader and Unread can sign in. Folders, read and starred state sync both ways; Google Reader apps can also add, rename, move and remove subscriptions.
- A "Reading apps" section in Settings to choose the username and app password apps sign in with. It is separate from the web password, stored hashed, and saving a new one signs every app out.

## [1.0.0] - 2026-11-03

First versioned release.

### Reading

- Three-pane layout (folders and feeds, article list, reading pane), or a card view that shows whole articles in the list.
- Unread / All views, a Starred view, and search across titles, article text and authors.
- Mark all as read, or mark articles older than a day or a week as read.
- Keyboard shortcuts: `j`/`k` next and previous, `s` star, `m` read/unread, `v` open original, `r` refresh, `Shift`+`A` mark all read, `a` add, `/` search.
- Article HTML is sanitized before display, and images load without sending a referrer.
- Light, dark and automatic themes, and a layout for phones.

### Subscriptions

- Subscribe with a feed URL or just a website address; the feed is found automatically.
- RSS 2.0, RSS 1.0 (RDF), Atom and JSON Feed.
- Folders with drag and drop, rename, move and unsubscribe; feeds that fail to load are flagged.
- OPML import and export.
- Feeds refresh in the background every 15 minutes, using ETag / Last-Modified so unchanged feeds cost almost nothing.
- Read, unstarred articles older than 90 days are cleaned up automatically.

### Running it

- One Node.js process and one SQLite file; optional password sign-in.
- Docker image `ghcr.io/tet0r/feedster` for amd64 and arm64, with a compose file that can be pasted into Portainer.
- The running version is shown in the sidebar. Every 5 minutes Feedster checks GitHub for a newer release and shows a banner when there is one.

### Fixed

- Feeds with a lot of escaped HTML no longer fail with "Entity expansion limit exceeded".
- The Docker container can write to its data volume.
