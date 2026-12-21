# Surfio | Your internet life, wrapped.

Turn your available Chrome history into a 12-slide recap and a shareable card. Works in desktop Chrome 115 or later. No account required.

**[Download Surfio-0.9.0.zip](https://github.com/Rudra-kh/surfio-releases/releases/download/v0.9.0/Surfio-0.9.0.zip)**

**New in 0.9.0** · [Optional yearly archive](#optional-yearly-archive) · [Update an existing installation](#updating-from-v080)

## Preview Surfio

[Skip to installation](#install-in-chrome) · All screenshots use demo data. Your recap depends on the history Chrome still has.

![Surfio dashboard with daily activity, top sites, categories and late-night visits](screenshots/surfboard.png)

### Rewind

See your browsing patterns in 12 slides. Hide site names before showing your recap to friends.

![The twelve Rewind slides, from visit totals to the final share card](screenshots/rewind.png)

<details>
<summary>Yearly recap and shareable cards</summary>

![Year-to-date dashboard showing available history since January 1](screenshots/year-recap.png)

![Surf Card editor with privacy controls and a social caption](screenshots/year-sharing.png)

<img src="screenshots/year-square.png" alt="Square recap for a feed post" width="47%"> <img src="screenshots/year-story.png" alt="Vertical recap for Stories" width="26%">

</details>

<details>
<summary>Surf DNA, Roast My Surf and Analytics</summary>

![Browsing personality, scoring evidence and roast intensity](screenshots/surf-dna.png)

![Hourly heatmap, calendar, weekday comparisons and domain rankings](screenshots/heatwave.png)

[All 12 personality designs](screenshots/personalities.png) · [Narrow dashboard layout](screenshots/mobile.png)

</details>

<details>
<summary>Extension popup, setup and privacy settings</summary>

![Quick stats and the option to hide site names](screenshots/popup.png)

![Choose dates and exclude sites before granting permission](screenshots/welcome.png)

![Local privacy preferences and history access controls](screenshots/privacy.png)

[First launch](screenshots/start.png) · [Loading](screenshots/loading.png) · [Site exclusions](screenshots/site-rules.png) · [Card editor](screenshots/cards.png)

</details>

## Install in Chrome

1. Download **Surfio-0.9.0.zip** above. Skip GitHub's automatic source code archives.
2. Extract the ZIP into a permanent folder such as Documents/Surfio. On Windows, right-click the ZIP and choose **Extract All**.
3. Enter `chrome://extensions` in Chrome's address bar. Turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted folder containing `manifest.json`. Keep that folder in place.
5. Click Chrome's puzzle-piece icon, open **Surfio** and click **Get started**.

## Updating from v0.8.0

Extract the ZIP, then copy its contents into your existing Surfio extension folder, replacing the old files. Keep the same folder path and Chrome profile. In `chrome://extensions`, click **Reload** on Surfio and reopen the dashboard. Check that the version is **0.9.0**. Removing the extension first can erase settings and archived counts.

## Generate your yearly recap

1. Choose **This year’s recap**. Optionally select **Exclude sites first** before allowing access.
2. Click **Discover My Surf** and approve Chrome's history permission. Keep the tab open while the report loads.
3. Select **Generate Rewind**. Use the arrow keys to navigate.
4. Open **Surf Card** on the dashboard or **Preview Surf Card** on the last slide. Choose **Square** or **Story**, review the preview, then download the PNG. Open **Social caption** to copy the text.

Surfio reads history locally and never changes it. The recap counts site entries since January 1 using records Chrome still has. It cannot recover expired or cleared visits or measure past screen time. Review your card before posting. Nothing is shared automatically.

## Optional yearly archive

1. Grant history access and set site exclusions first. In the dashboard open **Settings → Local yearly archive → Enable local archive**. The archive is off by default.
2. Open **Overview → This year’s recap**. The archive shows device-only monthly totals, active days and longest streak. Select **Previous year** for saved dates from last year or **Preview annual card** for a square PNG. The detailed dashboard, popup, Rewind and regular Surf Cards still use available Chrome history.
3. Surfio uses a local background worker and Chrome alarms to check completed days daily and at startup, even with the dashboard closed. **Update archive** catches up manually. Surfio can backfill up to 89 completed days subject to available history. It cannot recover expired visits. Long offline periods, deletion, time zone changes and incomplete history can leave gaps.
4. Only dates, visit counts and archive settings are saved locally. Counts can reveal activity patterns and survive Chrome history deletion. No URLs, domains or individual visits are archived. The current and preceding calendar years are retained. Use **Stop and delete archive** to erase them. Disconnecting also erases them. To add an exclusion, delete the archive first, save the rule and optionally enable it again. Expired counts cannot be rebuilt.

To uninstall, open `chrome://extensions` and select **Remove** on Surfio.
