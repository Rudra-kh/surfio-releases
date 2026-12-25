# Surfio privacy notice

This describes local version 1.0.0. Surfio has no account, server, advertising, telemetry, external AI service or automatic sharing.

## What permission means

Surfio asks for the optional Chrome history permission when you click **Discover My Surf**. Chrome grants access to the profile’s history as a whole. Your date selection limits the report in Surfio. Chrome’s permission includes the ability to change history, but Surfio uses only read operations and listens for history removal while a report is open.

You can decline and return later. Once allowed, opening the popup or dashboard starts a local scan. Closing the page ends its work. Only the optional archive runs background history checks. There are no host permissions or content scripts. The extension [disables use in incognito](https://developer.chrome.com/docs/extensions/reference/manifest/incognito).

## What the extension reads

- Chrome returns history rows that can contain full URLs, titles and lifetime counts. Surfio uses the exact URL temporarily to request visit details. It ignores titles and lifetime counts. It makes no attempt to extract search terms or parameters.
- The dashboard also requests the preceding equivalent period to calculate comparisons. The popup reads only the chosen range. Chrome may include excluded domains in its search response. Surfio recognizes their grouped domain locally, skips individual visit lookups for them and leaves them out of all counts.
- The per-URL response may contain visits outside the date range or from synced devices. Surfio processes visit identifiers, local timestamps, transition types and device flags in memory. By default only visits Chrome identifies as local contribute to your report.
- To estimate site opens, Surfio temporarily matches referring visit IDs to grouped sites and skips recognized same-site navigation and submissions. It never reads form contents. Missing referral information can affect counts.
- **Privacy & settings** can include synced visits already visible to Chrome. Surfio does not contact a sync service. Chrome’s own sync settings are separate.
- Surfio does not read form fields, passwords, page contents or open tabs. It cannot determine how long a page was actively used. A URL can itself contain sensitive text. Surfio never logs or stores it.

## What stays and what leaves

The report is in memory. It contains domain names, visit counts, calendar and hour totals, and derived statistics. Heatwave uses the same hourly totals for each date as the dashboard scan. Switching views or selecting a cell requires no additional history access. Surfio does not save the maps or selected cells. Analytics filters and sorts up to ten ranked domains in memory. The filter text stays in the open view. No domain lookup or remote icon request is made. Closing the report releases the page’s copy. Opening the popup can reveal domain names to people looking at your screen.

The selected preset or custom dates, synced-device preference and chosen roast intensity go into [chrome.storage.session](https://developer.chrome.com/docs/extensions/reference/api/storage#property-session). These preferences clear at the end of the browser session. Chrome manages the permission grant separately.

**Hide names** replaces the popup’s site names and initials with neutral labels until that popup closes. Counts and the personality stay visible. Other tabs and Rewind have their own display settings. Use exclusions to remove sites from calculations.

**Surf DNA and roasts stay on the device.** Surfio uses aggregate counts from the selected period, including visits to programming sites between midnight and 5 AM. A fixed set of rules scores twelve playful browsing patterns. The popup can show the winning name. Local roast templates use numerical activity statistics and omit site names. No model or third-party service receives any data. Scores, matches and jokes are never saved to extension storage.

**Rewind plays in the current tab.** Starting from the popup opens a new local report tab. Starting from a loaded dashboard reuses its report. Surfio keeps the slides, playback position and visibility choice in memory only. The timer advances slides and never measures browsing time. Full screen is optional.

Before presenting, choose **Hide site names** to replace the domain names on slides 4 and 5 with numbered labels. This lasts through replay until you close Rewind. Counts, categories, personality and jokes can still suggest interests. Site names remain visible in the dashboard and popup. Use an exclusion to remove a website from calculations altogether.

**Year recap and captions.** Surfio reads available Chrome records for this year and the matching previous-year comparison on the dashboard. The optional archive is separate. Copy caption writes only previewed text to your clipboard. It excludes domain and category lists. You decide where to post it.

**Downloads are optional.** Review the preview before sharing. Both cards include a Surfio illustration and branding.

- The Surf DNA personality card shows the name and a fixed caption. It omits dates and counts.
- The customizable Surf Card starts with dates, visit and site totals, peak hour and personality when available. You can turn these off, add other statistics and explicitly include up to three top websites, leading categories or a local roast. A detected gap in coverage stays visible.

**Review the preview.** Hiding a category removes its label and associated site names. Hiding a site also suppresses category labels. Either choice removes personality artwork, title and roast. Rewind’s Hide site names blocks adding domain names. Counts still include those visits. Use saved exclusions before creating a card to remove them from totals. Categories are approximate. Statistics, jokes and personality can suggest personal interests.

Card settings and previews live in memory until the editor closes. **Download PNG** saves a file. **Copy image** replaces the system clipboard with the preview where supported. Other apps and system clipboard history or sync may retain copies. Surfio never reads the clipboard or posts your image. Resetting Surfio cannot remove downloaded files, Chrome download records or clipboard copies.

**Site rules are persistent on this device.** If you choose a category or exclude a site, Surfio saves its grouped domain, category override if any, and exclusion flag in this extension’s Chrome local storage. Pasting a URL into the editor discards the path, query and fragment before saving. No list of visited sites is saved automatically. Rules can themselves reveal personal interests. They are visible to anyone using this Chrome profile and are independent of Chrome history deletion. No rules are sent to Chrome sync storage.

To exclude a domain before your first scan, choose **Exclude sites first** on the welcome screen. Removing a saved rule restores automatic classification and includes the domain in future scans. To retain a category override while including a site again, edit its rule and turn off exclusion.

All scripts, artwork, fonts, icons and domain rules are packaged with the extension. Its content security policy blocks page network connections. Site initials are generated locally. The development server uses a separate labeled fixture adapter. The installed build never falls back to fixtures.

**Optional Google Takeout import.** If you choose **Import 1-year Takeout**, the file you select (`History.json` or `MyActivity.json`) is read in memory using the browser's local file API. No history permission or network upload is required. URLs, paths, titles and favicons are discarded immediately during parsing; only grouped domains and timestamps remain in memory until you close the import or close the tab. Saved site rules and exclusions apply normally (`google.com` is excluded by default). Each separate sitting on a grouped domain counts as one visit (so returning later counts again, without inflating from internal clicks).

Performance and accessibility checks run in isolated test profiles with synthetic inputs. The extension includes no performance reporting or accessibility scanner. Keep any manual memory snapshots private because they can contain browsing data.

## Optional yearly archive

1. Grant history access and set site exclusions first. In the dashboard open **Settings → Local yearly archive → Enable local archive**. The archive is off by default.
2. Open **Overview → This year’s recap**. The archive shows device-only monthly totals, active days and longest streak. Select **Previous year** for saved dates from last year or **Preview annual card** for a square PNG. The detailed dashboard, popup, Rewind and regular Surf Cards still use available Chrome history.
3. Surfio uses a local background worker and Chrome alarms to check completed days daily and at startup, even with the dashboard closed. **Update archive** catches up manually. Surfio can backfill up to 89 completed days subject to available history. It cannot recover expired visits. Long offline periods, deletion, time zone changes and incomplete history can leave gaps.
4. Only dates, visit counts and archive settings are saved locally. Counts can reveal activity patterns and survive Chrome history deletion. No URLs, domains or individual visits are archived. The current and preceding calendar years are retained. Use **Stop and delete archive** to erase them. Disconnecting also erases them. To add an exclusion, delete the archive first, save the rule and optionally enable it again. Expired counts cannot be rebuilt.

The local IndexedDB record includes a random consent ID, enable date, failure status and calendar dates with counts. Anyone with access to the Chrome profile might see these patterns. No archive information is sent to a server. The alarms permission schedules local checks. Disabling history access clears the archive.

## Disconnect and reset

1. Open the dashboard and select the sliders icon for **Privacy & settings**.
2. Select **Disconnect history & reset Surfio**. Review the saved rules and choose **Confirm reset**. **Cancel** leaves access and rules unchanged. If you only saved rules before granting permission, choose **Reset Surfio** and confirm. When connected, Surfio requests removal of its history permission and clears its session preferences and all saved site rules. Open reports return to setup when notified.
3. To remove Surfio altogether, go to `chrome://extensions` and select **Remove** on its entry.

These actions leave your actual Chrome history untouched. Chrome retains or removes records under its own settings and policies. Expired or deleted records cannot be recovered by Surfio.
