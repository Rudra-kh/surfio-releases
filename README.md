# Surfio

**Your internet life, wrapped.**

Surfio is a local Manifest V3 extension that turns existing Chrome history (or a locally imported Google Takeout `History.json` / `MyActivity.json`) into a personal browsing recap. Version **1.0.0** adds full 1-year Takeout import, an expanded category catalog, personalized Surf DNA cards with updated scoring, 75 local roasts, refreshable social captions, an interactive spotlight tour, and a seasonal Dec 20 – Jan 5 snow theme. There is no account, backend or waiting period.

![Overview with synthetic domain rankings, activity and Surf DNA](docs/screenshots/surfboard.png)

![All twelve Surfio Rewind slides with demo data](docs/screenshots/rewind.png)

<details>
<summary>Preview the popup, Surf DNA and Analytics</summary>

![Extension popup with quick statistics](docs/screenshots/popup.png)

![Surf DNA profile and Roast My Surf](docs/screenshots/surf-dna.png)

![Analytics with hourly and calendar heatmaps, domain rankings and comparisons](docs/screenshots/heatwave.png)

</details>

[Narrow layout](docs/screenshots/mobile.png) · [All 12 personality cards](docs/screenshots/personalities.png) · [Onboarding](docs/screenshots/welcome.png) · [Site rules](docs/screenshots/site-rules.png) · [Artwork notes](docs/artwork.md)

**Overview** opens Surfboard. Select Daily or Hourly and use the arrow keys on the bars to read counts. Expand Longest streak for dates, or activate Late-night visits to see its time window and count. Select Generate Rewind to play the report.

**Analytics** opens Heatwave. Below the maps, filter the top ten domains and sort by domain, visits or share. Search covers only these ranked sites. The original ranks and shares always refer to the full selected period.

## Optional yearly archive

1. Grant history access and set site exclusions first. In the dashboard open **Settings → Local yearly archive → Enable local archive**. The archive is off by default.
2. Open **Overview → This year’s recap**. The archive shows device-only monthly totals, active days and longest streak. Select **Previous year** for saved dates from last year or **Preview annual card** for a square PNG. The detailed dashboard, popup, Rewind and regular Surf Cards still use available Chrome history.
3. Surfio uses a local background worker and Chrome alarms to check completed days daily and at startup, even with the dashboard closed. **Update archive** catches up manually. Surfio can backfill up to 89 completed days subject to available history. It cannot recover expired visits. Long offline periods, deletion, time zone changes and incomplete history can leave gaps.
4. Only dates, visit counts and archive settings are saved locally. Counts can reveal activity patterns and survive Chrome history deletion. No URLs, domains or individual visits are archived. The current and preceding calendar years are retained. Use **Stop and delete archive** to erase them. Disconnecting also erases them. To add an exclusion, delete the archive first, save the rule and optionally enable it again. Expired counts cannot be rebuilt.

## Share this year’s recap

**Why might the yearly count match Last 90 days?** Chrome [normally lists the last 90 days](https://support.google.com/chrome/answer/95589?hl=en). Surfio can only count available entries. The yearly dashboard shows the first counted date after filters and, once the year exceeds 90 days, the number of entries before the last 90 calendar days. Zero earlier entries does not prove inactivity.

Choose **This year’s recap** from the popup or dashboard. The report starts at local midnight on January 1 and ends at the scan. Chrome may have cleared or expired older records, so the report only reflects available history. Refresh for the latest visits.

Open **Surf Card**, choose **Square** or **Story**, and review the preview. Download the PNG, then expand **Social caption** and copy the text. The caption omits site and category lists even when you show them on the image. Review the personality and any optional joke before posting. Nothing posts automatically.

[Year overview](docs/screenshots/year-recap.png) · [Sharing controls](docs/screenshots/year-sharing.png) · [Square demo](docs/screenshots/year-square.png) · [Story demo](docs/screenshots/year-story.png)

The screenshots use deterministic demo data. The unpacked production build reads Chrome history only after permission is granted.

## What works in this milestone

- Setup in a full tab with an optional history prompt, a refusal state and a way to disconnect.
- Local **Google Takeout JSON import** (`History.json` / `MyActivity.json`) for full 1-year recaps today — parsed in memory with zero uploads, counting 1 visit per separate sitting per domain.
- **Interactive spotlight tour** (`Tour` button) explaining each button and feature, plus a plain-English **How to** guide for exporting Chrome history from Google Takeout.
- Previous calendar month by default. This year’s recap, last 7, 30 and 90 calendar days plus inclusive custom dates.
- Recorded visits, unique sites, active days, peak hour, busiest day, daily average and up to ten leading sites. Hover or focus the chart and use arrow keys, Home or End to inspect individual counts. Switch between daily and hourly views.
- Compact popup with quick date ranges, top three sites, temporary name masking, totals and shortcuts to Surf DNA, Rewind, the dashboard and privacy settings.
- A clickable breakdown by 12 approximate categories, with named categories shown first (`Other` last). The expanded built-in domain list is entirely local, `google.com` is excluded by default (restorable in Site rules), and you can override categories or exclude any site.
- Longest streak, streak ending on the last selected date, and the share of visits from midnight through 4:59 AM local time.
- Previous-period comparison covering visits, visits per day, sites, active days, longest streak and late-night share. Surfio withholds percentage changes when it detects missing data or cannot establish coverage of the earlier start.
- Heatwave with an interactive 7 × 24 grid, a monthly calendar, hourly detail for a selected date, weekday and weekend averages, and four time-of-day totals.
- Surf DNA with 12 illustrated personalities, match score, top driving signal, runner-up trait, a popup shortcut, and a breakdown of the points earned by each qualifying match.
- Roast My Surf with **75** local punchlines in Friendly, Sarcastic and Savage modes. Change the tone or move to another fact without scanning history again.
- Surfio Rewind with twelve animated, full-tab scenes, optional full screen, keyboard navigation, click-to-jump progress, swipes, replay and opt-in autoplay. Hide site names before presenting.
- Surf Cards with three themes, six selectable stats, optional site names, categories, roast and personality, privacy controls, **6 refreshable social captions**, square and Story PNGs and clipboard copy where available.
- Automatic **holiday snow theme** (Dec 20 – Jan 5 local time) with snowflakes, frosted buttons, a gliding Santa sleigh with clickable synthesized Jingle Bells, and a **Snow theme** toggle in Settings.
- A previewable 1080 × 1080 personality PNG with an illustration, name, fixed caption and Surfio branding. Downloads happen only on request.
- Local-device counts by default. You can include visits Chrome identifies as synced. All calculations use the current local time zone.
- Reduced motion, keyboard access, progress, refresh, error recovery and explicit empty states.

## How visits are counted

A **visit** estimates one entry into a website. Surfio uses individual Chrome history records in the selected date range. Background requests that leave no history record add nothing to your count.

| What happened | Visits added |
| --- | --- |
| You opened a site by typing its address or using a bookmark | 1 |
| You followed a link from a different site | 1 |
| You followed a link Chrome traces to the same grouped site, including another subdomain | 0 |
| Chrome marked the navigation as a reload, form submission, generated search, startup page or embedded frame | 0 |

For example, open a site, submit a form, refresh the results and follow an internal link. If Chrome identifies those actions, the site still has **one visit**. Leave for another site and follow a link back, and it has **two**. Surfio applies the same rules separately to the selected and comparison periods.

Chrome history cannot show exact tab opens or active browsing time. Surfio counts a link when its source is missing or outside the period, so some internal actions may count. Conversely, a restored tab marked as a reload or a new tab opened through an internal link may be skipped. See the [counting rules](ARCHITECTURE.md#from-consent-to-a-count) for implementation details.

## Install on Windows 11

If `E:\Surfio\dist\manifest.json` already exists from the current build, go straight to step 1. A new checkout needs Node.js 24 with npm. Open PowerShell and run the following commands in the project folder.

```powershell
Set-Location -LiteralPath 'E:\Surfio'
npm.cmd ci
npm.cmd run build
```

1. Open the regular Chrome profile whose history you want to analyze. Use a current stable version of Chrome.
2. Enter `chrome://extensions` in the address bar. Turn on **Developer mode** at the top right.
3. Click **Load unpacked**, select **E:\Surfio\dist**, then click **Select Folder**. That folder contains the built manifest and both pages.
4. Click the puzzle-piece **Extensions** button, pin **Surfio**, then click the angular Surfio S icon.
5. Select **Get started**. A full tab opens. Leave **Previous month** selected for the last complete calendar month. Confirm the dates shown.
6. Select **Discover My Surf**. Review Chrome’s history prompt and choose **Allow** if you agree. Chrome’s permission permits changes to history. Surfio only reads it.
7. Keep the dashboard open during the scan. On an empty result, try **Last 7 days**. The sliders icon opens **Privacy & settings**, including the optional synced-device switch.

For Chrome’s own instructions see [Load an unpacked extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked).

To update an existing installation after a build, click the reload arrow on Surfio at `chrome://extensions`, then close and reopen the dashboard and popup. Check the version reads **1.0.0**. After editing source, run `npm.cmd run build` before reloading. The extension works from local files with no development server.

## Test Phase 9 in Chrome

1. Reload Surfio at `chrome://extensions` and reopen its dashboard. Choose **Last 90 days**. While a scan runs, switch to **Last 7 days**. Only the last range should finish on screen. Compare totals after refreshing a completed historical range.
2. Press Shift+Esc in Chrome and enable **JavaScript memory** in the task manager column menu. Watch the dashboard during several scans of the same range. Compare live memory after each scan settles. Temporary spikes are expected. Look for persistent growth. DevTools Memory can force garbage collection between checks. Keep any diagnostics local because heap snapshots can contain history.
3. Tab to **Privacy & settings**, press Enter and then Esc. Focus should return to the trigger. Check Heatwave with arrow keys, try Rewind’s **Hide site names** with Windows Narrator and inspect the Surf Card preview at 200% zoom. Try reduced motion and check that dialogs remain usable.
4. Compare popup and dashboard counts for the same period, verify an exclusion, open Surf DNA, play Rewind and export both card formats. Use a disposable Chrome profile to exercise permission removal and reset.

For a repeatable synthetic workload, run `npm.cmd run build` followed by `npm.cmd run test:e2e -- tests/e2e/scale.spec.ts tests/e2e/accessibility.spec.ts`. The packaged UI runs in temporary profiles. Timing includes test interactions and excludes real Chrome database latency. See [measurement limits](ARCHITECTURE.md#phase-9-performance-and-accessibility).

## Test the Phase 8 experience in Chrome

[First popup](docs/screenshots/start.png) · [Setup](docs/screenshots/welcome.png) · [Loading](docs/screenshots/loading.png) · [Connected popup](docs/screenshots/popup.png) · [Privacy settings](docs/screenshots/privacy.png)

1. Use a fresh regular Chrome test profile to try setup without disturbing existing settings. Pin Surfio and choose **Get started**. Select a date range, choose **Exclude sites first** and save an exclusion. Confirm the count on the welcome screen. This requires no history grant.
2. Select **Discover My Surf** and decline Chrome’s prompt. Check that no statistics appear. Retry and allow access. Use a test profile with visits in the selected range for a nonempty report.
3. Try **Last 90 days** or **Refresh history**. During discovery the total is unknown. When checking visit details, the progress bar shows pages checked, including candidate pages for comparisons. Fast scans may finish before the animation appears. Turn off Windows animation effects to check reduced motion.
4. In the toolbar popup change the date preset, try **Hide names**, change dates again and use **Show names**. Closing the popup resets masking. Open a new dashboard from the popup to verify the chosen dates. Already open tabs keep their own range. Set custom dates in the full dashboard.
5. Open the sliders icon. Review access, synced visits, roast intensity, rule counts and **What does Surfio read?**. Choose **Disconnect history & reset Surfio** and **Cancel**. Your rules and access should remain.
6. Only in a disposable profile, repeat with **Confirm reset**. Expect setup, no saved rules, and the same history at `chrome://history`. Before permission, saved rules can also be cleared via **Reset Surfio**.

## Test Surf Cards in Chrome

![Surf Card editor with synthetic statistics](docs/screenshots/cards.png)

1. Choose a date range with visits. Select **Surf Card** in the header or **Preview Surf Card** on slide 12. Use at least 12 visits for personality and roast.
2. Try **Lagoon**, **Sunset** and **Aurora**. Switch from **Square** to **Story**. Toggle dates, visits, unique sites, peak hour, active days, longest streak and late-night share. Check the preview. The roast uses the intensity in Privacy & settings.
3. Scroll down the options. Names, category labels and jokes start off. Enable **Show top sites** and **Show leading categories**. Untick a website and verify its name disappears along with category labels, personality and joke. Recheck it, open **Hide categories** and hide a category represented by a leading site. Both the label and related names should disappear. Totals stay the same. Use site exclusions before generating a card to remove visits from totals.
4. Select **Download PNG** in each format. Compare the files with the previews. Check **Properties → Details** in Explorer for 1080 × 1080 and 1080 × 1920 respectively. Very long domain labels are shortened to fit.
5. **Copy image** replaces the system clipboard. When ready, click it and paste into a blank Paint window with Ctrl+V. If unavailable or blocked, download the PNG. Surfio never posts anything.
6. Try **Reset to defaults**, then change a setting, close and reopen the editor. Defaults should return. Open Rewind with **Hide site names** enabled and verify the editor does not offer site names.

## Test Surfio Rewind in Chrome

1. Select **Open dashboard** and choose **Previous month**. Wait for a completed report, note the date range and visit count, and select **Rewind**. Try the same button from Heatwave and Surf DNA. In the popup it opens a new tab with a fresh report.
2. Check the opening dates and device setting. **Dive in** advances one slide. With autoplay off the next slide should stay put. Try the navigation controls below and the twelve progress segments across the top.
3. Compare slides 2–8 to Surfboard. You should see visits, unique sites, top five, favorite, categories, busiest date and late-night share. Use **Hide site names** and check slides 4 and 5 for numbered labels. The choice lasts through replay. It leaves categories visible. Close Rewind to return to the report, where names are visible again.
4. Slide 9 shows how many leading sites together account for at least half of all visits. Compare slide 10 with your Surf DNA result. Slide 11 uses the selected roast intensity. Try **Another roast**. With 1–11 eligible visits these two slides show peak hour and streak instead. With zero visits there is no play button.
5. Select **Autoplay**. Each slide gets eight seconds. Pause partway through, wait longer than eight seconds, then resume. The slide should finish its remaining time. Switch tabs while playing and return. It should wait for **Resume**.
6. Check slide 12 stays open until you act. Select **Preview Surf Card**. Confirm there is no automatic download, then choose **Download PNG**. Compare the 1080 × 1080 file with the preview. Close the dialog, try **Replay** and exit. If autoplay reached the end, replay starts autoplay again.
7. Narrow the window and try zooming in. With Windows **Settings → Accessibility → Visual effects → Animation effects** off, reopen the player to check that transitions and decorative motion stop. Restore your setting after testing.

| Control | Action |
| --- | --- |
| ← / → or swipe right / left | Previous / next slide |
| Home / End | First / last slide |
| K | Start autoplay, pause or resume |
| Space | Toggle playback on the player surface or activate the focused button |
| R | Replay from the beginning |
| F | Enter or leave full screen when available |
| Esc | Close a preview, exit full screen or return to the dashboard |

See the [story and timing rules](ARCHITECTURE.md#phase-6-rewind).

## Test Surf DNA and Roast My Surf in Chrome

1. In the popup click **Open dashboard**, choose **Previous month**, then select **Surf DNA**. A range with at least 12 eligible visits unlocks both features. Try **Last 90 days** if needed. Reopen the popup to check the personality shortcut opens the same view.
2. Inspect **Why this match?** and open **Scoring details**. Expand another match to compare its three factors. Each entry shows how many points each factor contributed. The highest score wins. Refresh a completed range without changing the profile or rules and the same inputs should give the same ranking. See the [weights, targets and tie order](ARCHITECTURE.md#phase-5-surf-dna).
3. Under **Roast My Surf**, switch from **Friendly** to **Sarcastic** to **Savage**. The observed fact stays the same and the punchline changes. Use arrow keys while a mode has focus. Click **Another roast** to cycle through the facts supported by your report. No website names should appear in the jokes.
4. Reload the dashboard and check that the chosen intensity is still selected. Change it under **Privacy & settings → Roast intensity**. Any open Surf DNA tabs in this session should update without a new history scan.
5. Click **Preview personality card**. Inspect it, then choose **Download PNG**. Open the saved file and confirm the 1080 × 1080 image matches the preview. It omits dates, domains, counts and roasts. No image is posted.
6. On **Overview**, change a top site's category or temporarily exclude it. Check the totals and evidence again on **Surf DNA**. A change may affect the ranking without changing the winner. Restore the original site rule afterwards.
7. Choose a date with 1–11 eligible visits. Surfio explains the minimum and withholds the result, jokes and card. A range with zero visits shows the standard empty report. The personality is for entertainment only.

## Test Heatwave in Chrome

1. Open the dashboard and select **Last 90 days** on Surfboard. Note the visit total. Click **Analytics** and check that the dates and total match. The time zone appears above the map.
2. Turn on **Show counts**. Hover or click a cell to inspect it. A Monday at 9 AM combines visits from 9:00 through 9:59 AM across the Mondays in the range. Select a different cell, then try **Show peak**. The seven row totals should add up to the report total.
3. In **Calendar**, change months with the arrows or month menu. Pick a date with visits and select its hourly bars. Check that its total agrees with the Daily chart on Surfboard. Try a date with zero records and **Show busiest day**. Changing the visible month leaves the overall date range intact.
4. Tab into either map. Use the arrow keys to move, Home and End for the row, and Ctrl+Home and Ctrl+End for the first and last available cells. Escape dismisses a tooltip. Narrow the window to check horizontal scrolling inside the hourly grid.
5. In **Weekdays vs weekends**, divide each group's visits by its selected calendar days. This includes dates with zero recorded visits and a partial today. The bars compare the two daily averages. Saturday and Sunday count as weekends.
6. Add the four **Time of day** counts. They should equal the report total. The day starts with late night at midnight, morning at 5 AM, afternoon at noon and evening at 6 PM. Late night should match Surfboard. Percentages round independently.
7. Open **Choose custom dates…** and use the same date with known visits for **From** and **Through**. Click **Apply dates**. The other group should say **No dates in this range**. Striped hourly cells are outside the selection. A zero means Chrome returned no eligible visits for that hour.
8. Try a site exclusion on a completed range and check that both views drop the same visits. Restore the rule afterwards. Selecting cells and switching between reports use the existing scan. Click **Refresh history** to include newer visits.

## Try the Phase 3 features

1. **Categories.** Choose a period with known visits. Select a category to highlight its bar. Select it again to clear the highlight. Overview shows the four largest categories. Choose **All categories** for the complete distribution on Analytics. Unknown sites appear under Other. Categories reflect the grouped domain, so a multi-purpose site gets one label.
2. **Overrides.** Click a domain under Most visited. Note its visit count, select a different category and click **Save rule**. The visits should move between categories without changing the overall total. Reload the tab and check the override is still there. For any other domain, select **Site rules** in Categories or **Manage site rules** in Privacy & settings.
3. **Exclusions.** Pick a completed date range and enable **Exclude from reports** for that domain. Its grouped visits should disappear from the dashboard, popup and both comparison periods. Check the total fell by its previous count. If everything is hidden, **Manage site rules** remains accessible below the empty report.
4. **Restore.** Under saved rules click the site, switch off exclusion and save to keep its category override. The trash icon removes the entire rule and restores automatic classification. Neither action changes Chrome history.
5. **Streaks.** Use Daily to find a gap. Every date with at least one included visit extends a run. A zero breaks it. Expand **Longest streak** and compare the longest run with the one ending on the final selected day, which may be zero.
6. **Late nights.** Switch to Hourly. Add the 12 AM, 1 AM, 2 AM, 3 AM and 4 AM counts, then divide by all included visits. Compare with **Late-night visits**.
7. **Comparisons.** Previous month uses the preceding calendar month. For a completed custom range such as May 8–14, the earlier window is May 1–7. Last 7, 30 and 90 days and custom ranges ending today use the same time of day on the earlier final date. Check both date labels. Changes in late-night share use percentage points. A rise from 10% to 15% is 5 pp. A missing baseline should produce a message instead of a growth claim.

## Development

| PowerShell command | Purpose |
| --- | --- |
| `npm.cmd ci` | Restore the lockfile dependencies on a fresh checkout |
| `npm.cmd run dev` | Start a loopback-only Vite preview with synthetic history |
| `npm.cmd run typecheck` | Run strict TypeScript on the app, fixtures, configuration and tests |
| `npm.cmd test` | Run the Vitest suite |
| `npm.cmd run build` | Type-check, bundle both pages, check the manifest and assets, generate dependency notices |
| `npx.cmd playwright install chromium --no-shell` | Install the test browser once |
| `npm.cmd run test:e2e` | Test the current dist build in fresh Chromium profiles |
| `npm.cmd run check` | Run unit tests, build, and run browser checks in sequence |

In development, use the local URL printed by Vite. Open `/` for Surfboard, `/#heatwave` for Heatwave, `/#dna` for Surf DNA and roasts, `/#rewind` for the player, `/#welcome` for setup and `/popup.html` for the compact view. Look for the **Demo data** label. The preview never requests Chrome history. Its in-memory permissions and preferences reset when you reload. Use the unpacked build to test real profile data.

## How it works

React and strict TypeScript share rendering and state between two Vite entries. A thin browser adapter isolates Chrome APIs. A lazy-loaded reader discovers candidate URLs, splits full search intervals, reads individual timestamps with eight concurrent workers and streams site/time pairs into the counter. A bundled public suffix list handles subdomains and country-specific domains. Native SVG and CSS provide the charts and motion. Chakra Petch and Share Tech Mono are bundled locally with their licenses.

A common trap is using a page’s lifetime visit count for a specific month. Surfio checks individual timestamps and respects the next midnight as the exclusive end, including clock changes. See the [architecture and counting rules](ARCHITECTURE.md).

## Privacy

History is optional. No content scripts, host permissions, trackers, remote fonts, remote favicons or incognito access. Reports, Rewind slides, personality scores and jokes remain in page memory. Date, device and roast preferences use session storage. Site rules persist locally. Enabling the archive also stores daily counts in IndexedDB. **Disconnect history & reset Surfio** revokes access and clears both types of preferences without deleting browser history or files you downloaded. Read the [privacy notice](PRIVACY.md).

## Verification

Vitest covers range boundaries, daylight saving changes, malformed inputs, domain normalization, device filters, repeat visits, tied rankings, cancellation, concurrency, full result pages and API failures. It also checks category precedence, exclusion before visit retrieval, streak gaps, midnight cutoffs, matched periods and partial baselines. Heatwave tests verify hourly and daily totals, leap days, skipped and repeated hours, peak ties, partial dates, missing weekdays and time-of-day boundaries.

Surf DNA fixtures cover every personality, thresholds, tie order, the true intersection of programming and late-night visits, exclusions, devices, previous periods, roast conditions, tone changes and private inputs. Rewind tests cover sparse reports, site concentration beyond the top ten, tied dates, card fields, pause timing, stale callbacks and replay.

Playwright loads the unmodified dist build in a temporary browser profile, checks initial permissions, simulates refusal and initiates the actual request. Native permission buttons require a manual Chrome check. Thirteen more tests pre-grant history **only in disposable test copies**. They create intercepted test navigations and check the real History API, storage, popup, dashboard, rule persistence, exclusions and restoration. One advances the extension page clock by one month. Heatwave checks cover totals, tooltips, keyboard navigation across months, hourly details, a narrow window and a single-day selection. Surf DNA checks cover the popup shortcut, scoring evidence, all three intensities, live session updates, the minimum visit count and the downloaded PNG against its preview. Rewind checks cover both launch paths, all twelve slides, name masking, keyboard shortcuts, timed playback, pause on visibility change, native full screen when supported, reduced motion, long site names on narrow screens, the exact PNG and invalidation across tabs. Surf Card checks compare downloaded and clipboard image bytes to both previews. The test intercepts clipboard writes to protect the system clipboard and simulates refusal. Real OS paste needs manual verification. The experience tests cover exclusions before permission, masking and preset selection, both loading phases, reduced motion and reset cancellation. Permission removal is simulated in the required-permission test copy. Tests never open a personal profile. See [Playwright’s extension testing guide](https://playwright.dev/docs/chrome-extensions).

### Manual Chrome checklist

- Load the unpacked build. Try declining the native prompt. Confirm Surfio offers another attempt without showing statistics.
- Approve from the button. Check the previous month’s dates and try the other presets and a one-day custom window.
- In a fresh test profile, choose today and open a site. Reload the page, then refresh Surfio. The site's count should stay at one. Follow a link from another site back to it and refresh Surfio again. Expect two visits to that site.
- Open and close the actual toolbar popup. Check the three top sites against the dashboard for the same range. Try a large profile and monitor responsiveness.
- If sync is available, try both device settings. Disconnect in Surfio and confirm that the Chrome history page still contains your visits. Reopening Surfio should show setup.

## Limits and next work

Chrome may return only part of a period. Deleted, expired and otherwise unavailable records cannot be reconstructed. A zero means no matching records were returned. Each open page takes a fresh snapshot. Large histories can take time, and closing a popup ends its scan. Use the full tab for long scans.

Further accessibility checks, profiling and store preparation remain on the [roadmap](ROADMAP.md). See [AGENTS.md](AGENTS.md) for development conventions.
