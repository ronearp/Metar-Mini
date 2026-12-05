# METAR Mini v4.6

## New features

- Repeated airports in the 20-slot rotation share weather, runway data, and runway settings.
- Estimated density altitude in feet.
- Manual brightness, automatic brightness using the CYD light sensor, and a daily local-time screen schedule.
- Saved display inversion with live preview. Defaults to Off.
- Black or white display background.

## Fixes

- Five-minute METAR refresh, with a normal interval for valid empty HTTP 204 responses.
- The favored runway end keeps its place when the row fills.
- Automatic Wi-Fi retry after an idle startup setup portal and asynchronous Wi-Fi scanning.
- Buffered runway CSV download over HTTP/1.0, periodic cache refresh, shared airport alias matching, and runway listings when only an approximate magnetic heading is available.
- Improved VFR banner contrast, consistent version labels, and three-digit numeric wind directions.

Developed by Ron Earp and ChatGPT, with contributions by Chip Flemming.

## METAR Mini v4.5

- Darker VFR green, black background and white headings.
- Automatic, filtered and manual runway modes; alternate W13/KW13 runway matching.
- Manual runway pairs accepted without entering headings.
- Wind notation changed to `direction @ speed kt`.
- Up to 20 airports, Wi-Fi rescan, manual SSID, saved rotation interval and batched METAR requests.
- Original third-party enclosure and documentation included; preferred Aura enclosure linked only.

The uploaded source was preserved except for the agreed wind-format change. No new compilation or bench test was performed for this package. Verify the reconstructed TFT_eSPI header and compile/upload before tagging a release.

- Project-authored firmware licensed under PolyForm Noncommercial 1.0.0; see the root LICENSE file.
