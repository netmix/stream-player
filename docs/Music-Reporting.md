# Music Reporting

*** 

`[Pro]` Music Reporting logs the songs played on your stream and turns them into reports for the organizations that collect music royalties, such as SoundExchange, ASCAP, BMI, SESAC, GMR, PRS for Music, PPL and APRA AMCOS.

This feature is included in [Stream Player Pro](https://streamplayer.pro). Stream Player shows a preview of the settings only. If Radio Station Pro is also active, it does the logging instead, so plays are not counted twice.

**Intended use:** Music Reporting is for music only, including music shows where a host or DJ talks between songs. It is not intended for reporting comedy, spoken-word recordings or other audio.

**Check before you submit:** Report layouts are a starting point and may need adjusting before an organization accepts them. Licenses differ and templates change, so always compare a report with the current template from your organization. This page is not legal advice.

- [Getting Started](#music-reporting-quickstart)
- [How Plays Are Logged](#how-plays-are-logged)
- [Reporting Settings](#music-reporting-settings)
- [Play Log](#play-log)
- [Reports](#royalty-reports)
- [Track Catalog](#track-catalog)
- [Cross-Check](#cross-check)
- [Emailed Reports](#emailed-reports)
- [Status](#music-reporting-status)
- [Automation Webhook](#automation-webhook)
- [Troubleshooting](#music-reporting-troubleshooting)


### Music Reporting Quickstart

1. Make sure your Streaming URL is set in the plugin settings.
2. Go to Stream Player -> Settings -> Music Reporting.
3. Tick **Enable Music Reporting** and save. Nothing is logged until this is on.
4. If you report to SoundExchange, enter your **Name of Service** and **Transmission Category**.
5. After a few songs have played, open the **Play Log** tab to check that they are arriving.
6. When the period ends, open the **Reports** tab, choose a report and dates, and click **Download**.


### How Plays Are Logged

Music Reporting checks the song title on your stream on a schedule. When the title changes, it closes the previous play and starts a new one. Each play records:

- the start time, end time and length
- the artist and title, plus an ISRC if the title contains one
- the number of listeners, when your streaming server provides it
- the stream, and the Show on air if the Radio Station plugin is also active

Most streams only send the artist and title. Album, label, composer, publisher and ISRC come from your [Track Catalog](#track-catalog) or the [Automation Webhook](#automation-webhook). Reports always use the current catalog, so correcting a track also corrects its past plays.

**Talk between songs:** Some systems leave the last song title on the stream while a host is talking. If the song length is in your Track Catalog, the play is ended at that length so talk time is not counted. If it is not, long plays are marked with a **check** badge so you can review them.


### Music Reporting Settings

| Setting | Description |
| --- | --- |
| Enable Music Reporting | Turns logging on. Default: Off |
| Play Data Source | Check your stream on a schedule, wait for your automation software to send plays, or both. Only use both if they cover different streams, or plays are counted twice. |
| Polling Interval | How often to check the stream. Default: every minute |
| Streams to Monitor | Main stream only, or main and fallback streams. |
| Additional Streams | Other streams to log, one per line. Each is reported as its own channel. |
| Metadata Field Order | Whether your stream sends the artist or the title first. |
| Minimum Play Length | Shorter plays stay in the log but are left out of reports. Default: 30 seconds |
| Long Play Check | Marks plays longer than this when the song length is not known. Default: 10 minutes |
| Exclude Non-Music | Words or phrases that identify station IDs, ads and talk, one per line. Matching plays are left out of reports. |
| Keep Play Logs For | How long to keep plays before they are deleted. Default: 4 years |
| Look Up Missing ISRCs | Looks up missing ISRCs on MusicBrainz once a day. Only the artist and title are sent. Default: Off |
| Name of Service | Your service name as registered with SoundExchange. |
| Transmission Category | Your SoundExchange category code. For music programming, this is usually `A` for internet-only stations and `B` for a simulcast of an AM or FM broadcast. |
| Performance Count Method | Count the peak, starting or average number of listeners for each song. Default: peak |
| SoundExchange File Delimiter | Separate the columns with tabs or pipes. |


### Play Log

A list of every logged play. You can filter it by date, stream, or text such as an artist, title or label. It opens on the last 7 days, so change the dates to see older plays.

- **Missing ISRC** shows plays for tracks that have no ISRC yet.
- **Long Plays to Check** shows plays that may include talk time.
- **Exclude** leaves a single play out of reports. Excluded plays are crossed out, and you can include them again.
- **Edit** opens the track in the Track Catalog.
- **Download as CSV** downloads the plays you are currently viewing.


### Royalty Reports

Choose a report to load it, then set the dates or use the Last Month, Last Quarter or Last Week buttons. If you type the dates, click **Preview** to update the report. You can download the report or email it.

| Report | Use |
| --- | --- |
| SoundExchange Report of Use (ATP) | One row per recording with Actual Total Performances. |
| SoundExchange Report of Use (ATH / Play Frequency) | One row per recording and channel with Aggregate Tuning Hours. Only some services may use this option, such as eligible minimum fee webcasters. |
| ASCAP / BMI / SESAC / GMR Music Use | United States performing rights organizations. |
| PRS for Music (UK) | Musical works in the United Kingdom. |
| APRA AMCOS (Australia / New Zealand) | Musical works in Australia and New Zealand. |
| PPL (UK) | Sound recordings in the United Kingdom, with total listener hours. |
| Per-Play Log (Other Countries) | One row per play. See the list below. |
| Full Raw Export | Every stored field, for your own records or a custom template. |

**SoundExchange:** Each recording needs an ISRC, or both an album title and a marketing label. Under [United States regulations](https://www.ecfr.gov/current/title-37/chapter-III/subchapter-D/part-370/section-370.4), reports are due within 45 days after the reporting period ends, and must include a signed statement, which the plugin does not create. Keep a copy of each report for at least three years.

#### Per-Play Log Societies

| Country | Societies |
| --- | --- |
| Australia | PPCA |
| New Zealand | Recorded Music NZ |
| Canada | SOCAN, Re:Sound |
| Austria | AKM, LSG |
| Belgium | SABAM, PlayRight, SIMIM |
| Denmark | KODA, Gramex |
| Finland | Teosto, Gramex |
| France | SACEM, SCPP, SPPF |
| Germany | GEMA, GVL |
| Ireland | IMRO, PPI |
| Italy | SIAE, SCF |
| Netherlands | BUMA/STEMRA, SENA |
| Norway | TONO, GRAMO |
| Portugal | SPA, GDA, AUDIOGEST |
| Spain | SGAE, AGEDI/AIE |
| Sweden | STIM, SAMI, IFPI Sweden |
| Switzerland | SUISA, Swissperform |
| Argentina | SADAIC, AADI-CAPIF |
| Brazil | ECAD |
| Chile | SCD |
| Colombia | SAYCO, ACINPRO |
| Mexico | SACM, SOMEXFON, ANDI |
| Peru | APDAYC |


### Track Catalog

The catalog has one entry for each artist and title, added the first time a song is played.

- **Edit** a track to add its ISRC, album, label, composer, publisher, ISWC and song length.
- Untick **Music recording** for station IDs, ads and talk to leave them out of every report.
- **Import Library** adds details from a CSV export of your music library or automation software.
- **Export Catalog CSV** downloads the whole catalog.
- **Look Up Missing ISRCs** searches MusicBrainz for up to 10 tracks at a time. Always check the results before you submit a report.

The first row of an import file must contain the column names. Columns can be in any order.

| Column | Required | Example |
| --- | --- | --- |
| Artist | Yes | Nina Vale |
| Title | Yes | Midnight Signal |
| ISRC | No | USRC17607839 |
| Album | No | Signals |
| Label | No | Northside Records |
| Composer | No | Nina Vale / Sam Ortiz |
| Publisher | No | Northside Music Publishing |
| ISWC | No | T-034.524.680-1 |
| Duration | No | 3:35 |


### Cross-Check

Use this when an organization sends you a list of songs and asks whether you played them. Choose the dates and upload a CSV file with title and artist columns, an ISRC column, or all three. The results show which songs were played, how often, and when.


### Emailed Reports

Reports can be emailed weekly, monthly or quarterly.

- **Send Review Copy To** sends the reports you choose to your own address.
- **Society Email Addresses** sends each organization only its own report. Leave an address blank to skip that organization.

We recommend sending only review copies to yourself at first. Add an organization only if it has given you an address for submitting reports. Many use an online portal instead, in which case you can upload the file from your review copy.


### Music Reporting Status

This tab shows whether logging is on, when the stream was last checked, which song is playing on each stream, and whether the last reports were emailed.

WordPress only runs scheduled tasks when someone visits your site, so songs can be missed at quiet times. For reliable logging, ask your web host to set up a real server cron job. The Status tab shows the exact line to use for your site.


### Automation Webhook

If your automation software can send a web request for each song, it can send full track details, including the ISRC, label and composer.

1. Set **Play Data Source** to **Automation Webhook Only**.
2. Copy the web address and token from the **Status** tab. Keep the token private.
3. Set your software to send a `POST` request for each song:

        POST https://example.com/wp-json/stream-player-pro/v1/plays
        X-SPP-Token: your-secret-token
        Content-Type: application/json

        { "artist": "Nina Vale", "title": "Midnight Signal", "isrc": "USRC17607839",
          "album": "Signals", "label": "Northside Records", "duration": 215,
          "started_at": "2026-10-26T14:03:00Z", "listeners": 42 }

Only the artist and title are required. You can send one play, or a list of up to 500.


### Music Reporting Troubleshooting

| Problem | What to check |
| --- | --- |
| No plays appear | Check that Music Reporting is enabled and your Streaming URL is correct, then look at the Status tab. |
| The Play Log is empty | Change the dates. The log opens on the last 7 days. |
| Listener counts are 0 | Your streaming server may not share them. The Status tab shows which stream is affected. |
| Artist and title are swapped | Change the Metadata Field Order setting. |
| Station IDs or ads are in a report | Add them to Exclude Non-Music, or untick Music recording for the track. |
| One song is very long | A host was probably talking while the title stayed on the stream. Add the song length to the track, or exclude the play. |
| Emails do not arrive | Check that your site can send email. An SMTP plugin can help. |

Only administrators can see Music Reporting. Listener counts are stored, but not IP addresses or other listener details. Deactivating the plugin keeps your data.
