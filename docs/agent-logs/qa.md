# Agent log: qa

Newest entries at the bottom. One entry per run: date UTC, what merged (PR links), what is next, anything blocked.

## 2026-10-13 (UTC) QA run 1
- Last reviewed commit: c63baa195b54e7c4b81a25c4db6fac89eafca55e (PRs #44 to #76, last 24 h).
- Build and 48/48 tests pass on main. Rendered 800x480, 1024x600 and 1920x1080, light and dark, with all widget fixtures; default panes only (see #80).
- Opened: #78 [B] Space weather X-ray and Solar wind Bz clipped; #79 [G] map letterboxed at wide sizes; #80 [A] no way to screenshot non-default panes. Closed: none.
- Code scan of lookup (#66) found no password exposure to QML or logs, no QtWidgets in widgets, no http:// URLs. Widget diffs were not reviewed line by line this run.
- Health: one-page layout works with no scrolling, but compact-pane clipping remains in the Space weather and Solar wind cards (already seen on the real Pi). The Bands, Lookup, Weather, Sun/Moon and Solar trend panes are not yet reviewable visually.

## 2026-10-14 (UTC) QA run 2
- Last reviewed commit: a695f6555546b0db1f3e77535d084afe1a90e972 (PRs #77 to #115, 40 merges since c63baa1).
- Build and 82/82 tests pass on main. Rendered every pane widget (watchlist is not a pane) at 800x480 and 1024x600 (light and dark), default panes at 1920x1080. Closed since last run: #78, #79, #80 (closed by their fixers; the clipped Space weather/Solar wind cards, map fill and `--pane` option are confirmed fixed on main).
- Opened: #117 [E] weather DE/DX columns overlap; #118 [D] Sun & Moon Moonset row sliced at 1024x600; #119 [A] card footer elides the data age; #120 [B] X-ray plot axis letters overprint at 1920x1080; #121 [B] Solar trend labels truncated at 800x480; #122 [G] map labels collide / do not scale; #123 [F] Linux credential store is plain JSON (0600).
- Diff scan of the 40 PRs: no QtWidgets in widgets, no http:// URLs, no scrolling views, no passwords in Q_PROPERTY or logs, no weakened test assertions. Per-widget code was not read line by line.
- Health: one-page layout is solid at all sizes and the earlier clipping is fixed; the remaining problems are small text-fit issues in newer widgets (weather, Sun & Moon, Solar trend) plus footer elision hiding data age. Suggest a CI check that renders every widget at 800x480 and fails on clipped text.

## 2026-10-14 (UTC) QA run 3
- Last reviewed commit: dd9dab18555c64d82bd94594c35b72c8d8f86655 (PRs #116 to #168, 81 commits since a695f65).
- Build and 104/104 tests pass on main. Rendered 27 pane widgets at 800x480 and 1024x600 (light and dark) plus the default layout at 1920x1080; looked at the new EME, eclipse, Dst, NOAA scales, space-impact, radio, GPS, ADIF, OTA and fires panes. All fit their slots with no clipping or scrolling.
- Opened: none. Closed: #120 (X-ray axis letters fixed by #126, confirmed at 1920x1080). Still open: #150, #151, #152 (owner-filed).
- Diff scan: no QtWidgets in widgets, no http:// URLs, no passwords in QML or logs; UDP spot input binds to localhost unless LAN is chosen (off by default); FIRMS uses the public CSV, no key. Per-widget code was not read line by line.
- Minor, not filed: the card footer text ("Computed offline from the sys...", "...unreachable: No fixture for...") elides at 800x480; the age stays visible. The station column is half empty at 1920x1080.
- Health: layout is stable and the earlier text-fit issues are fixed; new panes behave honestly (Set up / Offline states when sources are missing). Remaining risk is data freshness on the real Pi (#150).

## 2026-10-14 (UTC) QA run 4
- Last reviewed commit: 7a4b360f9a322b1ab6a801df7a9ab357b57735ac (PRs #169 to #202, 71 commits since dd9dab1).
- Build and 124/124 tests pass on main. Rendered all 34 pane widgets at 800x480 and 1024x600 (light and dark) plus the default layout at 1920x1080. The truncation guard from #196 flags only quakes and fires.
- Opened: #203 [H] Quakes and Fires "Nearest ..." lines truncated at 800x480 and 1024x600. Closed: none. Still open: #150, #151, #152 (owner-filed).
- Diff scan: no QtWidgets, no http:// URLs, no passwords in QML or logs (telnet password stays in C++); the only ListView/Flickable uses are the time zone picker and settings. Two test assertions were changed but both follow intended behaviour changes (satellite default of two sub-points, stale Kp value). Per-widget code was not read line by line.
- Health: layout stays one-page with no scrolling and the new panes show honest Stale / Set up states; the only text-fit regressions are the two hazards panes. Fixture-only renders show DX weather as missing because the fixture set has one weather file, which is not a product bug.

## 2026-10-14 (UTC) QA run 5
- Last reviewed commit: 10253097793bfeb649bad0bd19110ac027a2c91d (PRs #204 to #227, 48 commits since 7a4b360).
- Build and 132/132 tests pass on main. Rendered all 35 pane widgets at 800x480 and 1024x600 (light and dark) and the default layout at 1920x1080, with no station configured so most panes show their Set up state. No text truncation was reported and nothing scrolls. Quakes and Fires render without truncation, so #203 is fixed on main. Still open: #150, #151, #152 (owner-filed).
- Opened: #229 [A] Main.qml safeArea bindings throw TypeErrors at shutdown (SafeArea is destroyed before the QML engine, from #216).
- Diff scan: test changes are additive only; no weakened assertions seen. Per-widget code was not read line by line. Panes were not rendered with a configured station, so the data-filled layouts of new panes (sun/moon extras, weather clouds, storm forecast) were not reviewed this run.
- Health: build, tests and layout are stable and new panes stay honest (Set up / Offline / Stale states). The only new defect is a harmless but noisy shutdown warning.

## 2026-10-14 (UTC) QA run 6
- Last reviewed commit: 36311105586b1b37cf7d982ed7fd2ec3f050b412 (PRs #228 to #259, 58 commits since 1025309).
- Build and 137/137 tests pass on main. Rendered the default layout at 800x480 and 1024x600 (light and dark) and 1920x1080 (dark), with a configured test station, plus every pane widget at 800x480 and 1024x600 (dark). The truncation guard reported nothing and nothing scrolls. Weather shows Loading because the fixture set has no matching weather file (fixture gap, not a product bug). Contact sheets were only skimmed this run, so the data-filled layouts of the new panes were not checked closely.
- Opened: #261 [A] callsign shown twice in the station card; #262 [G] map labels still collide with symbols, the path line and map buttons. Closed: none. Still open: #150, #151, #152, #246, #247 (owner-filed; #250 and #254 merged toward #246 and #247, not verified closed by me).
- Diff scan: no QtWidgets, no scrolling views, no passwords in QML or logs, no weakened assertions (no removed test assertions). The ADS-B model reads http://127.0.0.1:8080 (local PiAware only, off unless a receiver exists).
- Health: layout is stable and honest (Set up / Stale / Live states). Only cosmetic issues were found this run.

## 2026-10-14 (UTC) QA run 7
- Last reviewed commit: 13cfb911cd10219c41966928e749ddc77a0e71a7 (PRs #260 to #292, 65 commits since 3631110).
- Build and 142/142 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station) and every pane widget at 800x480 and 1024x600 (dark); no truncation or TypeError was logged and nothing scrolls. Looked closely at Sun & Moon (moon disc), Next eclipse, GPS, Space weather impact and the map; all fit and show honest Live / Set up / Stale states. Eclipse date (6 Feb 2027 annular) and sunrise/sunset values are plausible.
- Opened: none. Closed: none (#261 and #262 are already closed). Still open: #150, #151, #152, #246, #247, #269, #281 (owner-filed or owner-input).
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; no removed test assertions. Per-widget code was not read line by line; the footer text still elides at 800x480 (minor, not filed).
- Health: layout is stable and the new panes behave honestly. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 8
- Last reviewed commit: eec6c48f59f65b185b7064bf5a5cf145ed214b5d (PRs #293 to #323, 53 commits since 13cfb91).
- Build and 145/145 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station) and 37 pane widgets at 800x480 and 1024x600 (dark; contact sheets viewed at 1024x600). Nothing scrolls and no warnings were logged. bandactivity and watchlist have no pane id to render.
- Opened: #325 [D] daylight chart vertical jumps at UTC wrap; #326 [E] weather header labels overlap (Metric label has no elide). Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 (owner-filed or owner-input).
- Minor, not filed: station card "Short path · 5573 KM · 51 DEG / TRUE" wraps with an orphan "·"; Sun & Moon DX column touches the pane edge at 800x480; map labels still sit on markers.
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; changed test assertions all follow intended behaviour additions. Per-widget code was not read line by line.
- Health: build and tests are green and panes stay honest (Live / Stale / Set up / Offline). Two cosmetic defects found; remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 9
- Last reviewed commit: 7ea1ba5e5fa810cc653af20e42f547df99969888 (PRs #324 to #346, 40 commits since eec6c48).
- Build and 148/148 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station) and 39 pane widgets at 800x480 and 1024x600 (dark; Planets, Next eclipse, PSKReporter, Weather viewed closely). Nothing scrolls and no QML warnings were logged. The only truncation report is the Weather header "DE · San Francisco, US" in its Loading state, caused by the fixture set not matching the test station (fixture gap, not a product bug).
- Opened: none. Closed: none (#325 and #326 are already closed). Still open: #150, #151, #152, #246, #247, #269, #281 (owner-filed or owner-input).
- Diff scan: no QtWidgets, http://, scrolling views, new Qt-version-gated APIs or password handling in added code; the two removed test assertions (planet marker count, air line) follow the intended behaviour additions. Per-widget code was not read line by line; the new Timers page and alarms were not rendered.
- Health: build and tests are green, layouts fit and panes stay honest (Live / Stale / Set up / Offline). No new defects found; remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 10
- Last reviewed commit: bc889c676e8a7832623326d2615febce725c19ff (PRs #347 to #367, 41 commits since 7ea1ba5).
- Build and 151/151 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station) and the new hams.at and GPS panes at 800x480 (dark); both fit and show honest Live / Set up states. The other panes were not re-rendered this run.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, scrolling views or password handling in added code; no removed test assertions. New network code: hams.at (HTTPS, fixture present) and the ADS-B endpoint now configurable via options.ini (host and port validated, falls back to 127.0.0.1:8080, http only to the user's own receiver). GPS serial device path is regex-restricted to /dev/tty* and /dev/serial/*. Per-widget code was not read line by line.
- Health: build and tests are green, layouts fit and panes stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 11
- Last reviewed commit: ecf3fa7a273326dced802870d213b7c03e14a15b (PRs #368 to #382, 30 commits since bc889c6).
- Build and 152/152 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, no station file took effect so the station card shows Set up); header, Space weather, Solar wind, DX cluster and map fit with honest Live / Stale / Set up states and nothing scrolls. The new Settings page (blanking, time zone search), Weather card changes and WSPR overlay were not rendered this run.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; no removed test assertions. Screen blanking is software-only (black overlay) with unit tests; any options change calls touch() and so wakes a blanked screen (minor, not filed). WSPR parser ships with a fixture. Per-widget code was not read line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 12
- Last reviewed commit: 286a07897de0a623ec659c1c9393524827e3d3e3 (PRs #383 to #398, 34 commits since ecf3fa7).
- Build and 154/154 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station): nothing scrolls, panes show honest Live / Stale / Set up states, footers elide with an ellipsis at 800x480 (known, minor). The phone and landscape-phone layouts, WSPR-of-DE, satellite transmitter and footprint changes were not rendered this run.
- Opened: [A] station card path line wraps with an orphan "·" (first noted in run 8). Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, scrolling views, password handling, new http:// or removed test assertions in added code. The tvOS SatelliteStore.swift fetches CelesTrak over HTTPS with no fixture or offline test (Swift side, minor, not filed). Per-widget code was not read line by line.
- Health: build and tests are green and layouts stay honest. One cosmetic defect filed; remaining risk is data freshness on the real Pi (#150).

## 2026-10-15 (UTC) QA run 13
- Last reviewed commit: 7e43bd20acfc43f6b493f69094037cf234b0d415 (PRs #402 to #412, 22 commits since 286a078).
- Build and 157/157 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark): nothing scrolls, no QML warnings, panes show honest Live / Stale / Set up states and footers elide cleanly. The station file in the test config dir did not take effect (card shows Set up), so the #403 path-line wrap fix, Settings saved configurations, band-activity pane and alarms persistence were not rendered.
- Opened: none. Closed: none (the run 12 station-path wrap issue is no longer open after #403). Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; no weakened tests (the removed path_text assertions were rewritten with #403). Saved configurations (config_store.hpp) exclude station and credentials and validate names; UDP multicast group is validated IPv4 multicast only. Per-widget code was not read line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 14
- Last reviewed commit: f13cbb3 (PRs #413 to #422, 23 commits since 7e43bd2).
- Build and 157/157 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station that took effect): nothing scrolls, panes show honest Live / Stale / Set up states. The Big Clock page, Settings, TLE editor and the new satellite/launch/EME changes were not rendered.
- Opened: [G] Venus and Mercury map labels overlap. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http:// or password handling in added code; no removed test assertions. A ScrollView was added inside the satellites TLE text editor (field scroll, not page scroll; not filed). User TLE saving is size-limited, validated and written atomically beside options.ini.
- Health: build and tests are green and layouts stay honest. One cosmetic defect filed; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 15
- Last reviewed commit: 848dcd6 (PRs #424 to #436, 24 commits since f13cbb3).
- Build and 157/157 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (light and dark, configured test station that took effect) plus the satellites, launches and EME panes: nothing scrolls, states are honest (Live / Stale / Set up / Offline), the Venus/Mercury labels no longer overlap at 1024x600. The EME Apsis row only appears when the pane is tall enough (by design). Launch-pad map labels can be long (e.g. "Martian Moons eXploration (MMX)"), minor, not filed.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http://, scrolling views, password handling or removed test assertions in added code. Per-widget code was not read line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 16
- Last reviewed commit: 35594b2 (PRs #437 to #444, 15 commits since 848dcd6).
- Build and 156/156 tests pass on main (one fewer than run 15: qt-dashboard-regression went with the retired legacy dashboard in #444, expected). Rendered the default layout at 800x480 and 1024x600 (light and dark, configured test station that took effect): nothing scrolls, panes show honest Live / Stale / Set up states. The Sun & Moon next-season row, Settings Exit card and 1920x1080 were not re-inspected this run.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; no weakened tests. Season times (#442) are computed offline (Meeus) and checked against 2026 almanac values within 3 minutes. Settings Exit (#438) needs a second tap and is hidden on iOS. Minor, not filed: sun_regression.cpp prints its "checks, failures" line before the new season checks run.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 17
- Last reviewed commit: 02cab7f (PRs #445 to #449, 10 commits since 35594b2).
- Build and 156/156 tests pass on main. Rendered the default layout at 800x480 dark (unconfigured station): nothing scrolls, the shortened station hints (#447) fit without clipping, panes show honest Live / Set up states. Other sizes and light theme not re-rendered (only two strings changed in src/).
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: the only src/ changes are two hint strings; the rest is tvOS Swift (map DX view, quake detail) and docs. No QtWidgets, http:// or weakened tests. Swift not reviewed line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 18
- Last reviewed commit: aad0012 (PRs #450 to #453, 7 commits since 02cab7f).
- Build and 156/156 tests pass on main. Rendered the default layout at 1024x600 and 800x480 (dark, unconfigured station) at text size Normal and 150 %: Normal is clean and nothing scrolls. At 150 % and 800x480 the Space weather title is elided and the footer reasons are cut. Light theme, 1920x1080 and 115/130 % not rendered.
- Opened: #454 [A] text size 150 % truncates pane chooser title at 800x480. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: text size (#452) is validated to 100/115/130/150 and tested for default, rejection and restart; map zoom test (#450) adds coverage, none removed. No QtWidgets, http:// or password handling. tvOS Swift not reviewed line by line.
- Health: build and tests are green and layouts stay honest at default settings. One minor opt-in layout defect filed; remaining risk is data freshness on the real Pi (#150).

## 2026-10-16 (UTC) QA run 19
- Last reviewed commit: 2c000a4 (PRs #455 to #459, 10 commits since aad0012).
- Build and 156/156 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (dark and light, unconfigured station): nothing scrolls, panes show honest Live / Stale / Set up states, the 800x480 titles are whole. #454 was already closed by #456 (pane badge drops to a dot when the title needs the width); 150 % text size was not re-rendered.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: no QtWidgets, http://, scrolling views or password handling in added code; no weakened tests. Moon bright-limb tilt (#457) uses the Meeus ch. 48 position angle minus the parallactic angle and has new regression checks; the visual orientation was not compared against a real sky chart. tvOS Swift not reviewed line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 20
- Last reviewed commit: 6895136 (PRs #460 to #463, 7 commits since 2c000a4).
- Build and 156/156 tests pass on main. The only non-tvOS change is a test (pane chooser must categorise every registered widget, #461); no Qt source changed, so no screenshots were re-rendered this run.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: tvOS Open-Meteo weather (#463) and HF band card (#462) are Qt-free C++ cores with new regression tests; no http://, secrets or personal data in added code. Swift not reviewed line by line.
- Health: build and tests are green. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 21
- Last reviewed commit: ef6807c (PRs #464 to #472, 18 commits since 6895136).
- Build and 158/158 tests pass on main. Rendered the default layout at 800x480, 1024x600 and 1920x1080 (dark and light, unconfigured station): nothing scrolls, titles and footers fit, panes show honest Live / Set up states. New opt-in features (RBN spots, UDP sets DX, accent colour, satellite frequency column, EME QR) were not rendered. Startup prints one `qt.core.qobject.connect: invalid nullptr parameter` warning in offscreen mode; not traced, not filed.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: RBN (#468) is opt-in, receive-only, needs a callsign, uses a backoff reconnect and is bounded to 200 reports / 15 min, with regression tests. Vendored Nayuki QR encoder (#470) has a provenance doc and tests. No QtWidgets, http://, scrolling views or password handling in added code; no weakened tests. tvOS Swift not reviewed line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 22
- Last reviewed commit: 88af226 (PRs #473 to #481, 16 commits since ef6807c).
- Build and 160/160 tests pass on main. Rendered the default layout at 800x480 and 1024x600 (dark and light, unconfigured station, empty fixtures): nothing scrolls, titles and footers fit, panes show honest Offline / Set up states. 1920x1080 and the new Meshtastic pane with live data were not rendered.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: the new Meshtastic widget (#476/#478/#480) is opt-in, reads from a user-configured node, reports "live" only after a well-formed frame, drops its map layer when the link is lost, retries with backoff, and has regression tests. WWFF feed (#481) adds a fixture and tests. No QtWidgets, http://, scrolling views or password handling in added code; no weakened tests. tvOS Swift not reviewed line by line.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 23
- Last reviewed commit: bc24808 (PRs #482 to #487, 11 commits since 88af226).
- Build and 160/160 tests pass on main. Rendered the default layout at 800x480 and 1024x600 (dark and light, unconfigured station, empty fixtures): nothing scrolls, titles and footers fit, panes show honest Offline / Set up states. The new IOTA group name on DX cluster rows (#485) was not rendered with live spots; it is hidden in compact mode.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: IOTA group names (#485) parse a downloaded JSON defensively (ref regex, name capped at 60 chars), poll weekly through the shared transport and have regression tests with a fixture. tvOS keep-awake, pixel shift and dim (#484, #487) are opt-in; Swift not reviewed line by line. No QtWidgets, http://, scrolling views or password handling in added code; no weakened tests.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 24
- Last reviewed commit: f936b83 (PRs #488 to #490, 4 commits since bc24808).
- Build and 160/160 tests pass on main. Rendered the default layout at 800x480 and 1024x600 (dark and light, unconfigured station, empty fixtures): nothing scrolls, titles and footers fit, panes show honest Offline / Set up states. The new Maidenhead square lines (#490, zoom >= 3) were not rendered zoomed in.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Diff scan: #490 adds pure square-line geometry with count and field-exclusion checks and a zoom-gated render test; no QtWidgets, http://, scrolling views or password handling; no weakened tests. tvOS (#489) is a docs-only change.
- Health: build and tests are green and layouts stay honest. No new defects; remaining risk is data freshness on the real Pi (#150).

## 2026-10-17 (UTC) QA run 25
- Last reviewed commit: 878763c (PR #492 only, a docs-only agent log, plus my own run 24 log since f936b83).
- No source, test or workflow changes since run 24, so the build, tests and screenshots from run 24 still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 24. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 26
- Last reviewed commit: 79ca4d4 (PRs #493 and #494 only, both docs-only agent logs, since 878763c).
- No source, test or workflow changes since run 24, so the build, tests and screenshots from run 24 still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 24. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 27
- Last reviewed commit: e71f5ee (PRs #495 and #497 only, both docs-only agent logs, since 79ca4d4).
- No source, test or workflow changes since run 24, so the build, tests and screenshots from run 24 still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 24. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 28
- Last reviewed commit: a0cb397 (PR #498 only, my own run 27 log, since e71f5ee).
- No source, test or workflow changes since run 24, so the build, tests and screenshots from run 24 still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 24. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 29
- Last reviewed commit: dc8ab56 (PR #499 only, my own run 28 log, since a0cb397).
- No source, test or workflow changes since run 24, so the build, tests and screenshots from run 24 still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 24. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 30
- Last reviewed commit: d7b5fae (PRs #500 to #502 since dc8ab56). #501 is the only source change: Big Clock shows local sidereal time beside the auxiliary line (`StationModel::lstTime`, `BigClockPage.qml`). Diff reviewed: reuses `aux_time_text`, no duplicated maths, single elided caption line (no overflow or scroll), no network or credential code, Qt 6.4-safe. Build and all 160 ctest tests pass on main. No CLI path renders the Big Clock overlay in a screenshot, so its layout was checked from the QML only.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; the new Big Clock LST line looks sound. Minor gap: no test covers `lstTime` or the dedup against the aux line. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-18 (UTC) QA run 31
- Last reviewed commit: f89b3ea (PR #503 only, my own run 30 log, since d7b5fae).
- No source, test or workflow changes since run 30, so the build, tests and screenshots from that run still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 30. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 32
- Last reviewed commit: da74df4 (PRs #504 and #505 since f89b3ea). #505 is the only source change: vendored truncated ELP2000-82B lunar theory (`src/domain/astro_elp.{hpp,cpp}`, `elp82b_terms.inc`, `elp_regression` test, third-party note with source and licence). Diff reviewed: domain-only, no UI, network, credential or QtWidgets code, Qt-independent, tests compare against full-theory values and Meeus 47.a with tight tolerances (not weakened), provenance documented. Cosmetic only: `elp_moon` computes the same `fmod` twice in the return statement. Not wired into the eclipse model yet, so no screenshot change. Build and all 161 ctest tests pass on main; screenshots from run 24 still apply (no QML changes).
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; the ELP groundwork looks sound and is not yet user-visible. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 33
- Last reviewed commit: bf08310 (PRs #506 and #507 since da74df4). #507 is the only source change: `eclipse_contacts()` solver (`src/domain/astro_eclipse_contacts.cpp`) on the vendored ELP moon, with `eclipse_contacts_regression`. Diff reviewed: domain-only, no UI, network, credential or QtWidgets code, Qt-independent, not yet wired into the Eclipse card (the WIDGETS.md note says so honestly). Tests compare with NASA greatest-eclipse times and totality durations (8 s tolerance for 2024 and 2027). The 2017 case uses a 100 s tolerance on a 160 s duration, which is loose but justified in a comment (Meeus Sun path offset); worth tightening once a better Sun is used. Build and all 162 ctest tests pass on main; no QML changes, so screenshots from run 24 still apply.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; eclipse contact groundwork is sound and not yet user-visible. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 34
- Last reviewed commit: f0a4d4b (PR #508 only, my own run 33 log, since bf08310).
- No source, test or workflow changes since run 33, so the build, tests and screenshots from earlier runs still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 33. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 35
- Last reviewed commit: 2313a2a (PRs #509 to #511 since f0a4d4b). Source changes: #510 truncated VSOP87D Sun (`astro_vsop.cpp`, generated `.inc`, generator script, `vsop_regression` vs Meeus 25.b, third-party note) now used by the eclipse contact solver, and #511 `AlarmsModel::reload()` wired to `optionsChanged` so restored configurations apply alarms at once (test added, Settings caption updated). Diffs reviewed: domain/UI-model only, no network, credential or QtWidgets code, tests not weakened, Qt 6.4-safe. The only QML change is one caption string, so earlier screenshots still apply. Build and all 163 ctest tests pass on main.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; both changes look sound. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 36
- Last reviewed commit: da566cd (PRs #512 to #515 since 2313a2a). Only non-doc change is #514: `apple.yml` now passes `-qmldir=src` to `macdeployqt` and smoke-tests the packaged app (checks `Resources/qml/QtQuick`, renders a 1024x600 `--offline` screenshot) in both the arm64 and universal jobs. Diff reviewed: workflow only, no secrets, sound. #515 is docs (eclipse residual notes, honest "not wired" wording kept). No source or QML changes, so the build, tests and screenshots from earlier runs still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new in behaviour; the Mac bundle fix closes a real packaging gap and now has a smoke test. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-19 (UTC) QA run 37
- Last reviewed commit: 4e4c4e4 (PRs #516 and #517 since da566cd). #517 is the only source change: `TextEntryHint` (`src/platform/apple_textentry.*`, iOS-only `.mm` using GameController) shows a warning under `FormField` text fields only when the iPad app runs on a Mac (#513); the message is empty everywhere else, so layouts are unchanged. Diff reviewed: no network, credential or QtWidgets code, tests added (`text-entry-hint-regression`), Qt 6.4-safe. Build and all 164 ctest tests pass on main; a 1024x600 dark `--offline` screenshot is unchanged and clean.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; the new hint is inert off iOS. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 38
- Last reviewed commit: a95a1d8 (PRs #518 and #519 since 4e4c4e4). #519 is the only source change: session-only demo mode (`AppSettings::demoMode`, Settings card, "Stop demo" in the pane long-press menu; `PaneSlot.qml` forces a 10 s rotation over all widgets while on). Diff reviewed: not persisted, saved rotations untouched (test added), no network, credential or QtWidgets code, Qt 6.4-safe. Cosmetic only: QML hard-codes `10` instead of using `AppSettings::kDemoSeconds`. Build and all 164 ctest tests pass on main; screenshots were not repeated (one new Settings card, no layout change to panes).
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: main builds and passes tests; demo mode looks sound and is off by default. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 39
- Last reviewed commit: 32233eb (PR #520 only, my own run 38 log, since a95a1d8).
- No source, test or workflow changes since run 38, so the build, tests and screenshots from earlier runs still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 38. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 40
- Last reviewed commit: 0b74176 (PR #523 and #522 since 32233eb). #523 adds `packaging/apple/check_ios_plugins.sh` and an `apple.yml` step that fails the iOS build when a statically linked Qt Quick plugin is missing from the binary (#521). Diff reviewed: script and workflow only, no secrets, sound. #522 is my own run 39 log.
- No source or QML changes, so the build, tests and screenshots from earlier runs still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new in behaviour; the iOS plugin check closes a silent blank-app failure mode. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 41
- Last reviewed commit: 511accd (PR #524 only, my own run 40 log, since 0b74176).
- No source, test or workflow changes since run 40, so the build, tests and screenshots from earlier runs still apply; they were not repeated.
- Opened: none. Closed: none. Still open: #150, #151, #152, #246, #247, #269, #281 plus the owner-input issues.
- Health: nothing new to review; main is unchanged in behaviour since run 38. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 42
- Last reviewed commit: d028a93 (PRs #528, #533, #534 since 511accd). #533 (sun/moon) and #534 (sensors, weather) are QML-only fit fixes for #529/#530: shorter DE/DX headers and values, `HorizontalFit` plus elide, a smaller Moon disc, a "Clock" caption that elides, and "DE"/"DX" weather labels. #528 is the 1.0 release-focus doc. Diffs reviewed: no network, credential, QtWidgets or Qt 6.4 problems; no tests changed. Build and all 164 ctest tests pass on main. Rendered Sun & Moon, Weather and Host sensors with a configured station (offline fixtures) at 800x480 and 1024x600, light and dark: no clipping; Moon rise/set and season rows drop out at 1024x600 by design. Sensors Clock row and weather data were not exercised (no fixture for them in this render); 1920x1080 not repeated.
- Opened: none. Closed: #529 (fixed by #533, verified by screenshots at 800x480 and 1024x600). Still open: #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; the small-screen clipping fixes look good. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-20 (UTC) QA run 43
- Last reviewed commit: bc3a43d (PRs #536 and #537 since d028a93; #535 was my run 42 log). #536 extends the truncation guard in `src/ui/main.cpp` to report text clipped by its card or window (exempt: `clipOk`, `elideOk`, flickables) and adds 1024x600 to the `qml-app-truncation-*` tests. #537 wraps Space alerts headlines (two lines max) and makes the Sun image decode synchronous. Diffs reviewed: QML and test-harness only, no network, credential, QtWidgets or Qt 6.4 problems, no tests weakened. Build and all 165 ctest tests pass on main. Default layout rendered at 800x480 and 1024x600 (dark): no clipping; the Space alerts and Sun cards were not rendered with data (no fixture wired into that render).
- Opened: none. Closed: none. #531 and #532 stay open: the guard still only walks the default layout, not every pane id as #532 asks, and #531's "age reflects the image's real fetch time" part is not addressed by #537.
- Still open: #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; the stricter guard is a good safety net. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-21 (UTC) QA run 44
- Last reviewed commit: 02c2a3d (PRs #539 and #540 since bc3a43d; #538 was my run 43 log). #539 adds the Balloons pane (SondeHub telemetry, `src/widgets/balloons/`, map layer, fixture and tests); #540 is the README and screenshots. Diffs reviewed: fixture-served, no secrets or QtWidgets, Qt 6.4-safe, no tests weakened. Build and all 167 ctest tests pass on main. Rendered the Balloons pane at 800x480 and 1024x600 (dark, configured station, stale fixture): layout fits, but the empty-state message is never shown (#541). Not checked: the size of the real one-hour global SondeHub payload on a Pi, and Balloons with fresh data (fixture is hours old).
- Opened: #541 (Metric hides the caption when unavailable). Closed: none. Still open: #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests. The new Balloons pane is sound apart from the invisible empty-state text. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-21 (UTC) QA run 45
- Last reviewed commit: 6492ec9 (PR #543 since 02c2a3d; #542 was my run 44 log). #543 moves the Balloons empty-state text out of the Metric caption into its own `Text` in `BalloonsCard.qml` (fixes #541). Diff reviewed: QML only, no network, credential, QtWidgets or Qt 6.4 problems, no tests changed. Build and all 167 ctest tests pass on main. Rendered Balloons at 1024x600 (dark, configured station, fixtures): "None heard in the last 30 min" is now visible and nothing clips. 800x480 rendered but not inspected closely; light theme and 1920x1080 not repeated.
- Opened: none. Closed: #541 (verified by screenshot). Still open: #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; the Balloons empty state now works. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-21 (UTC) QA run 46
- Last reviewed commit: a715353 (PR #545 since 6492ec9; #544 was my run 45 log). #545 adds the pi-gen image scaffold, kiosk and updater units, `image.yml` and a `--first-run` flag that opens Settings when no station is configured. Diff reviewed: the C++/QML change is tiny and uses existing properties (`station.configured`, `settingsLayer`); no QtWidgets, Qt 6.4 or credential problems; no tests changed. The build, tests and screenshots were not repeated (no widget change). The image itself was not built or run.
- Opened: #546 (the root hourly updater installs an unverified .deb, including the rolling pre-release). Closed: none. Still open: #531, #532, #527, #526 (image unvalidated on a device), #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour for widgets; the new packaging is a security concern until the update path is verified. Remaining risk is data freshness on the real Pi (#150).

## 2026-10-21 (UTC) QA run 47
- Last reviewed commit: 8259c98 (PRs #548 and #549 since a715353; #547 was my run 46 log). #548 adds the optional hams.at API key (C++-only `hamsatKey()`, Settings password field, bearer transport, 401 fallback to the public list, cache never shown as personalised, credentials file stays owner-only). #549 makes the Pi updater opt-in, stable-only and checksum-verified with rollback. Diffs reviewed: no QtWidgets, Qt 6.4 or QML credential exposure problems; new regression tests added, none weakened. Build and all 167 ctest tests pass on main. The hams.at pane and the new Settings card were not rendered (no screenshots this run), so their layout at 800x480 and 1024x600 is unchecked.
- Opened: none. Closed: none. Commented on #546: the release workflow does not publish a SHA256SUMS next to the .debs, so the new updater can never install anything. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues (#400 may now be answerable by #548).
- Health: main builds and passes tests; the credential handling in the new key feature looks right. Remaining risk is data freshness on the real Pi (#150) and the unchecked layout of the new Settings card.

## 2026-10-21 (UTC) QA run 48
- Last reviewed commit: e7128ed (PRs #551 and #552 since 8259c98; #550 was my run 47 log). #551 adds a rough landing ETA for descending sondes (`landing_eta_s`, Balloons detail line); #552 adds tomorrow's high/low to the Weather line (`forecast_days=2`, bounded parse, tests added). Diffs reviewed: fixture-served, no secrets, QtWidgets or Qt 6.4 problems, no tests weakened. Build and all 167 ctest tests pass on main. Default layout rendered at 800x480 and 1024x600, light and dark: no clipping. Balloons rendered with no data; Weather stayed on "Loading" (fixtures not matched in this render), so the longer "Tmrw" line is unchecked for fit at 800x480.
- Opened: #553 (#551 ETA ignores the report's age, so a 25-minute-old report still shows "landing in ~12 min"). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; layout is stable. Remaining risk is data freshness on the real Pi (#150) and unchecked fit of the longer Weather line.

## 2026-10-21 (UTC) QA run 49
- Last reviewed commit: 8734ffa (PRs #554 and #555 since e7128ed; both are agent log-only PRs, #554 my run 48 log). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #553, #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 48 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather line.

## 2026-10-22 (UTC) QA run 50
- Last reviewed commit: a157fcd (PR #557 since 8734ffa; #556 was my run 49 log). #557 subtracts the report age from the Balloons landing ETA (new `landing_eta_remaining_s`, "probably landed" when elapsed). Diff reviewed: no network, secrets, QtWidgets or Qt 6.4 problems; regression checks added, none weakened. Build and all 167 ctest tests pass on main. No QML changed, so screenshots were not repeated; the "probably landed" wording was not rendered.
- Opened: none. Closed: #553 (verified in code and tests). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; behaviour is stable. Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather line.

## 2026-10-22 (UTC) QA run 51
- Last reviewed commit: 66d3825 (only #558, my run 50 log, since a157fcd). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 50 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather line.

## 2026-10-22 (UTC) QA run 52
- Last reviewed commit: 76f310d (only #560 since 66d3825; #559 was my run 51 log). #560 is a CI-only change to `apple.yml`: the iPad Simulator step now reads the bundle id from the built app's Info.plist (the old hard-coded `org.hamclockpro.app` was wrong) and fails if the app is not running 15 s after launch. No source, tests, QML or widgets changed, so the build, tests and screenshots were not repeated. The step is still `continue-on-error` and its first real result was not seen, so #521 stays open (tvOS launch check is still missing).
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 50 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather line.

## 2026-10-22 (UTC) QA run 53
- Last reviewed commit: 0409e87 (PR #562 since 76f310d; #561 was my run 52 log). #562 adds an approximate landing point for descending sondes (`landing_point()`, "lands ~N km DIR from you" in the Balloons detail line). Diff reviewed: pure C++ over the existing SondeHub feed, no new network code, secrets, QtWidgets or Qt 6.4 problems; regression checks added, none weakened. The previous-frame logic relies on SondeHub's frame keys iterating in time order (ISO datetimes, so true today). Build and all 167 ctest tests pass on main. There is no Balloons fixture in the repo, so the longer detail line could not be rendered and its fit at 800x480 is unchecked.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes tests; behaviour is stable. Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-22 (UTC) QA run 54
- Last reviewed commit: 6e76a77 (only #563, my run 53 log, since 0409e87). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-22 (UTC) QA run 55
- Last reviewed commit: 0e801b3 (only #564, my run 54 log, since 6e76a77). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 56
- Last reviewed commit: 9e7e348 (only #565, my run 55 log, since 0e801b3). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 57
- Last reviewed commit: a8d5874 (only #566, my run 56 log, since 9e7e348). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 58
- Last reviewed commit: 39a44b5 (only #567, my run 57 log, since a8d5874). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 59
- Last reviewed commit: 1b07ae5 (only #568, my run 58 log, since 39a44b5). No source, test, workflow or widget change landed, so the build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 53 (builds and passes tests then). Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 60
- Last reviewed commit: fecdf8e (#570 balloon flight trail, plus my run 59 log #569, since 1b07ae5). Build clean, 167/167 ctest pass. #570 diff reviewed: trail parse is bounds-safe, test added not weakened, WIDGETS.md updated, layer removed when stale; no contract violation found. Screenshots not repeated (map overlay only, no new layout).
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes all tests. Remaining risk is data freshness on the real Pi (#150) and the unchecked fit of the longer Weather and Balloons detail lines.

## 2026-10-23 (UTC) QA run 61
- Last reviewed commit: 175e353 (#575 astro Find-in-the-sky domain model, #576 Apple sky-pointer maths and iOS privacy strings, plus my run 60 log #571, since fecdf8e). Build clean, 169/169 ctest pass. Diffs reviewed: no UI or QML change (screenshots not repeated), tests added, WIDGETS.md updated and honest about what is not done, no network code, no secrets, angle wrapping and lock hysteresis look correct; no contract violation found.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes all tests. Remaining risk is data freshness on the real Pi (#150), the unchecked fit of the longer Weather and Balloons detail lines, and that the new sky-finder pane will need a 1024x600 layout check when it lands.

## 2026-10-24 (UTC) QA run 62
- Last reviewed commit: 611d775 (#577 Apple sky-finder attitude and sensor feed, #579 UI phone layout audit log, #580 astro pass-schedule include predicate, #581 Apple SkyFinder controller and haptic, plus my run 61 log #578, since 175e353). Build clean, 171/171 ctest pass. Screenshots not repeated (no QML or layout change). Tests were added, not weakened; no network code, no secrets.
- Opened: #582 ([F] sky sensor: extra CMMotionManager per available() call, dangling owner in handler, silent magnetic fallback, active flag set when sensor unavailable). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes all tests. Remaining risk is iOS sensor code that Linux CI cannot exercise, data freshness on the real Pi (#150), and the 1024x600 fit of the sky-finder pane once it lands.

## 2026-10-24 (UTC) QA run 63
- Last reviewed commit: 96beb5c (#584 Passes pane schedule, #585 Apple sky sensor fixes, #586 Passes starred satellites and Starred filter, plus my run 62 log #583, since 611d775). Build clean, 173/173 ctest pass. Rendered 800x480, 1024x600 and 1920x1080 in both themes, plus the new Passes pane with live rows at 1024x600 (fits, no scroll, columns readable). #582 was already closed by #585 (verified in the diff).
- Opened: #587 ([A] 800x480 render shows the dashboard cropped, unstable between runs, not Passes-specific). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds and passes all tests; 1024x600 is clean. Remaining risk is the 800x480 fit (#587), data freshness on the real Pi (#150), and the Passes pane's tap targets (small text-only filter and star hit areas) on the real touchscreen.

## 2026-10-24 (UTC) QA run 64
- Last reviewed commit: 9b313fa (#589 800x480 screenshot fix and telnet offline guard, #590 astro ISS-class magnitude, #591 Apple pass reminders, plus my run 63 log #588, since 96beb5c). Build clean, 176/176 ctest pass. Rendered 800x480, 1024x600 and 1920x1080 in both themes: 800x480 now shows the full dashboard (the #587 crop is fixed and the issue is closed), the other sizes are clean.
- Diffs reviewed: tests added, not weakened; telnet panes no longer open sockets under --offline/--fixtures; reminder planning clamps lead time and rejects past passes; no secrets or personal data.
- Opened: none. Closed: none (#587 was already closed by #589). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds, passes all tests and renders correctly at all three sizes. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and the Passes pane tap targets on the real touchscreen.

## 2026-10-24 (UTC) QA run 65
- Last reviewed commit: 00c7660 (#593 astro Passes phone-size render note, plus my run 64 log #592, since 9b313fa). Docs and agent-log changes only (WIDGETS.md one line, astro.md); no source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 64 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and the Passes pane tap targets on the real touchscreen.

## 2026-10-24 (UTC) QA run 66
- Last reviewed commit: 911ecd9 (#595 eclipse totality/annular contact times, #596 air temperature 3 h range caption, plus my run 65 log #594, since 00c7660). Build clean, 176/176 ctest pass. Rendered 800x480, 1024x600 and 1920x1080 in both themes: clean, no clipping (new Eclipse row only shows at rowsFit >= 6, range caption only when not compact).
- Diffs reviewed: tests added, no network code, no secrets; one test assertion is vacuous and one header comment is misplaced.
- Opened: #597 ([D] vacuous Dallas totality assertion, misplaced comment in sensors_read.hpp). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds, passes all tests and renders correctly at all three sizes. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-24 (UTC) QA run 67
- Last reviewed commit: f7aafc3 (#599 eclipse test fix for #597, plus my run 66 log #598, since 911ecd9). Build clean, 176/176 ctest pass. Test-only change; no QML or layout change, so screenshots were not repeated. The Dallas assertion now checks the real outcome and an annular case was added.
- Opened: none. Closed: none (#597 stays open: the misplaced `format_temp_range` comment in sensors_read.hpp is not yet fixed; commented). Still open: #597, #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds, passes all tests and is unchanged in behaviour since run 66. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 68
- Last reviewed commit: 0260a9b (#601 Big Clock analog face option, plus my run 67 log #600, since f7aafc3). Build clean, 176/176 ctest pass. Rendered the Big Clock page with the analog face at 800x480, 1024x600 and 1920x1080 in both themes (local-only QML tweak to open the page, reverted): dial, hands and digital lines fit with no clipping or scroll.
- Diffs reviewed: setting validated and persisted with a restart test, no network code, no secrets; dial is UTC-only and repaints on time ticks (not on theme change, minor).
- Opened: none. Closed: none. Still open: #597, #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main builds, passes all tests and renders correctly at all three sizes. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 69
- Last reviewed commit: d36f59a (only my run 68 log #602 merged since 0260a9b). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #597, #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 70
- Last reviewed commit: 0b57808 (#606 hide TV overscan and screen blanking cards on iOS, plus agent logs #603-#605, since d36f59a). The only source change is two `visible: Qt.platform.os !== "ios"` lines in SettingsPage.qml; behaviour on Linux/Pi is unchanged, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #597, #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 71
- Last reviewed commit: 7ba1b92 (#608 move `format_temp_range` above the PeakHistory comment, plus my run 70 log #607 and wx log, since 0b57808). The only source change is a comment move in sensors_read.hpp; no behaviour change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: #597 (verified on main: #599 fixed the Dallas assertion and added an annular case, #608 fixed the comment). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 72
- Last reviewed commit: dca3264 (only my run 71 log #609 merged since 7ba1b92). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-25 (UTC) QA run 73
- Last reviewed commit: 45883f7 (only my run 72 log #610 merged since dca3264). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 74
- Last reviewed commit: f5ec7e9 (only my run 73 log #611 merged since 45883f7). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 75
- Last reviewed commit: 17b3474 (only my run 74 log #612 merged since f5ec7e9). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 76
- Last reviewed commit: 4b8c6a0 (only my run 75 log #613 merged since 17b3474). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 77
- Last reviewed commit: 3478047 (only my run 76 log #614 merged since 4b8c6a0). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 78
- Last reviewed commit: d25df15 (only my run 77 log #615 merged since 3478047). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-26 (UTC) QA run 79
- Last reviewed commit: c533308 (only my run 78 log #616 and the UI agent's run 72 log #617 merged since d25df15). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 80
- Last reviewed commit: f123673 (only my run 79 log #618 merged since c533308). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 81
- Last reviewed commit: 4d8c122 (only my run 80 log #619 merged since f123673). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 82
- Last reviewed commit: 7045234 (only my run 81 log #620 merged since 4d8c122). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 83
- Last reviewed commit: a27999d (only my run 82 log #621 merged since 7045234). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 84
- Last reviewed commit: 1a93bb8 (only my run 83 log #622 merged since a27999d). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-27 (UTC) QA run 85
- Last reviewed commit: 2f9220c (merged since 1a93bb8: my run 84 log #623 and docs-only #624, App Store privacy/support pages). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 86
- Last reviewed commit: 87391b1 (only my run 85 log #625 merged since 2f9220c). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68 (builds, passes 176/176 tests, renders correctly at all three sizes). Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 87
- Last reviewed commit: 10aea08 (merged since 87391b1: my run 86 log #626 and #627, pure-maths camera AR projection for Find-in-the-sky, #573). Reviewed #627: projection, roll direction, zenith and behind-camera handling are correct, new test is not weakened, no QtWidgets/new Qt APIs or network code. Main builds and passes 177/177 tests. No QML or Linux-visible UI change, so screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68. Remaining risk is iOS code Linux CI cannot exercise (the camera layer that will consume #627), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 88
- Last reviewed commit: 00eb867 (only my run 87 log #630 merged since 10aea08). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 89
- Last reviewed commit: 9f704d0 (only my run 88 log #631 merged since 00eb867). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68. Remaining risk is iOS code Linux CI cannot exercise (the camera layer that will consume #627), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 90
- Last reviewed commit: 43db071 (merged since 9f704d0: my run 89 log #632 and #633, aspect-fill camera preview FOV maths, #573). Reviewed #633: focal length, portrait rotation and aspect-fill crop are correct, invalid input falls back to defaults, new test is not weakened, no QtWidgets/new Qt APIs/network code. Main builds and passes 178/178 tests. No QML or Linux-visible UI change, so screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi since run 68. Remaining risk is iOS code Linux CI cannot exercise (the camera layer that will consume #627/#633), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-28 (UTC) QA run 91
- Last reviewed commit: 3f7f9cc (merged since 43db071: #628 adaptive pane grid, #634 sky finder left out of iOS builds, #635 privacy policy, my run 90 log). Main builds and passes 182/182 tests; #628 extends the pane tests rather than weakening them, no QtWidgets/new Qt APIs/network code. Screenshots at 800x480, 1024x600 and 1280x720 are correct.
- Opened: #638 ([A] pane grid renders empty at 1920x1080). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: the Pi sizes are fine, but #628 left the pane area blank at 1920x1080 in both themes, the first visible regression since run 68. Remaining risk is iOS code Linux CI cannot exercise, data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-29 (UTC) QA run 92
- Last reviewed commit: 8507bee (merged since 3f7f9cc: #637 AVFoundation camera FOV reader, #640 phone Settings fit, #641 phone layout with two panes and compact station card, #644 version 1.0.0, #642 tvOS TestFlight upload, #646 pane grid 1920x1080 fix, my run 91 log). Main builds and passes 184/184 tests; diffs add no QtWidgets, scrolling containers, password exposure or network code, and the one test change is an added assertion. Screenshots at 800x480, 1024x600 and 1920x1080 in light and dark are correct, with no clipping beyond known truncation of stale footers at 800x480.
- Opened: none. Closed: none (#638 was already closed by #646; verified fixed on main, 1920x1080 now shows five panes plus the map). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy and the 1080p regression is resolved. Remaining risk is iOS/tvOS code Linux CI cannot exercise (phone layout, camera layer), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-29 (UTC) QA run 93
- Last reviewed commit: 1df00d0 (merged since 8507bee: #645 iPhone/iPad parity pass, my run 92 log #647). Main builds and passes 187/187 tests. Reviewed #645: Keychain secret store is only set on Apple builds (Pi still uses owner-only credentials.ini), writeAccounts leaves the file alone if the store refuses, passwords are not exposed to QML or logs, per-config-dir keys keep scratch profiles from touching real ones; tall-area pane grid only affects height > width so Pi sizes are unchanged, pane tests gained assertions, no QtWidgets/new Qt APIs/network code. Screenshots at 800x480 and 1024x600 in light and dark are unchanged and correct, with only the known truncation of stale footers at 800x480.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy and unchanged in behaviour on the Pi. Remaining risk is iOS/tvOS code Linux CI cannot exercise (Keychain store, phone layout, camera layer), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-29 (UTC) QA run 94
- Last reviewed commit: 0572e03 (only my run 93 log #649 merged since 1df00d0). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is iOS/tvOS code Linux CI cannot exercise (Keychain store, phone layout, camera layer), data freshness on the real Pi (#150), and Passes pane tap targets on the real touchscreen.

## 2026-10-29 (UTC) QA run 95
- Last reviewed commit: 01ce85e (merged since 0572e03: #648 adaptive panes for every widget plus audit fixes, #651 tvOS version 1.0.0, my run 94 log #650). Main builds; 186 of 187 tests pass. `qml-app-truncation-1512x982` fails here (exit 4, Sun & Moon status badge clipped at the card edge in the spill pane). Reviewed #648: no QtWidgets, scrolling containers, password exposure or network code seen in the diff; pane tests gained assertions. Screenshots at 800x480, 1024x600 and 1920x1080 in light and dark are correct.
- Opened: #652 ([A] Sun & Moon badge clipped at 1512x982). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: the Pi sizes are fine. #648 left a desktop-size clipping regression in the Sun & Moon spill pane, which CI did not catch, so the guard may depend on fonts. Remaining risk is iOS/tvOS code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-29 (UTC) QA run 96
- Last reviewed commit: 82b125d (merged since 01ce85e: #656 status badge width tracks dotOnly, my run 95 log #653). Main builds and passes 187/187 tests, including `qml-app-truncation-1512x982`, so #652 is fixed on main and already closed. #656 is a one-line change in StatusBadge.qml with no QtWidgets, scrolling, network or credential code. Screenshots were not repeated for this one-line change.
- Opened: none. Closed: none (#652 was already closed). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy and the 1512x982 clipping regression is resolved. Remaining risk is iOS/tvOS code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-29 (UTC) QA run 97
- Last reviewed commit: fa180ce (only my run 96 log #658 merged since 82b125d). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is iOS/tvOS code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-30 (UTC) QA run 98
- Last reviewed commit: d997638 (merged since fa180ce: #655 iPhone widgets, #659 tvOS parity rebuild, #661 iPad portrait map, #668 Apple attribution, #667 weather place wrapping, #666 map menu position, #664 Mac shortcuts, #663 Mac sleep/wake, #662 tvOS off-main parse, plus CI/TestFlight fixes, my run 97 log). Main builds and passes 193/193 tests. Qt-side diffs (28 files under src) add no QtWidgets, scrolling containers, password exposure or network code, and no test assertions were removed. Screenshots at 800x480, 1024x600 and 1920x1080 in light and dark are correct; stale/set-up states are honest and nothing is clipped beyond the known truncated stale footers at 800x480. Most of the diff is Swift (Apple apps), which Linux CI cannot exercise.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy and unchanged in behaviour on the Pi. Remaining risk is iOS/tvOS/Mac code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-30 (UTC) QA run 99
- Last reviewed commit: 7a40add (merged since d997638: #671 satellite pass alerts, #636 bands phone fit, #675/#676/#677/#680/#684/#689, #691/#692/#693 unit and clock fixes, #700 device location, my run 98 log). Main builds; 203 of 204 tests pass. `widget-satellites-sat_alert_service_regression` times out at 60 s under ctest; run directly it passes (32 checks) but takes about 97 s. Screenshots at 800x480 and 1024x600 (light, dark) are correct, with only the known truncated stale footers at 800x480. The 1920x1080 shots rendered without error but were not inspected.
- Opened: #715 ([D] sat alert service test takes ~97 s, times out). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes, but #671 added a test slow enough to make CI flaky and a possible slow pass recompute on the Pi. Remaining risk is Apple code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-30 (UTC) QA run 100
- Last reviewed commit: e844520 (merged since 7a40add: #720 sat alert test 97 s to 7 s, #704 station file load error, #705 time zone follows station location, #706 poll rates, #673 data polling robustness, #717 macOS location, #703 Mac menu bar, #688 phone swipe carousel, tvOS/iPhone QA fixes, #681 release pipeline). Main builds and passes 214/214 tests, including the sat alert test (#715 is fixed by #720). The src diff adds no QtWidgets, scrolling containers or password exposure, and no test assertions were removed. Screenshots at 800x480 and 1024x600 (light, dark) are correct; stale and set-up states are honest.
- Opened: none. Closed: none (#715 was already closed). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes and CI is no longer flaky on the sat alert test. Remaining risk is Apple code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-30 (UTC) QA run 101
- Last reviewed commit: d47a0f6 (merged since e844520: #707 new installs take units/clock/date from the device region, #705/#706 already covered, #730/#729/#724 Apple location, #725/#722/#721/#699 tvOS panes, #731 fetch test DNS determinism, #732 iCloud duplicate-file CI check, run 100 log). Main builds and passes 215/215 tests. The Qt-side src diff (11 files) adds no QtWidgets, scrolling, password exposure or new network code; #707 only writes region defaults when options.ini lacks the keys, so existing installs are unchanged. Screenshots were not repeated: no widget QML changed apart from the Apple-only "Use my location" button in Settings, which is hidden on Linux.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes. Remaining risk is Apple/tvOS code Linux CI cannot exercise and data freshness on the real Pi (#150).

## 2026-10-30 (UTC) QA run 102
- Last reviewed commit: bfbef21 (merged since d47a0f6: #683 one Accounts section in Settings for HamQTH, QRZ, HamAlert, hams.at and DX cluster, #728 tvOS satellite pass banner, my run 101 log). Main builds and passes 224/224 tests. The #683 src diff adds no QtWidgets or scrolling container, and passwords and keys stay in C++ (`lookupPasswordFor`, `hamAlertPassword` are not Q_PROPERTY or Q_INVOKABLE getters; QML only calls the save methods). New regression tests cover the lookup, DX cluster, HamAlert and hams.at account paths and no assertions were removed. Settings is not covered by the widget fixture renders, so the Accounts layout was not inspected at 800x480.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes. Remaining risk is the unviewed Accounts layout on the 7-inch Pi and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-30 (UTC) QA run 103
- Last reviewed commit: ce8afe7 (only my run 102 log #737 merged since bfbef21). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-31 (UTC) QA run 104
- Last reviewed commit: e0ae136 (merged since ce8afe7: #739 App Store metadata field-limit test, my run 103 log #738). The diff is one new test plus its CMake registration and an Apple agent log line; no src, QML, workflow or existing test change, and no assertions were removed. Build, full ctest and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-31 (UTC) QA run 105
- Last reviewed commit: 4a2d5a1 (only my run 104 log #740 merged since e0ae136). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-31 (UTC) QA run 106
- Last reviewed commit: 6e5aef5 (only my run 105 log #741 merged since 4a2d5a1). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-31 (UTC) QA run 107
- Last reviewed commit: 1c79f98 (only my run 106 log #742 merged since 6e5aef5). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-10-31 (UTC) QA run 108
- Last reviewed commit: ebd2fdc (only my run 107 log #743 merged since 1c79f98). No source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-01 (UTC) QA run 109
- Last reviewed commit: 41b48c0 (merged since ebd2fdc: my run 108 log #744, spots run 61 log #745). Only docs/agent-logs changed; no source, test, QML or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-01 (UTC) QA run 110
- Last reviewed commit: 4001580 (merged since 41b48c0: my run 109 log #746, Apple #747). #747 removes step-level `continue-on-error` from the Simulator launch step in apple.yml (job-level stays informational, per #521); no source, QML, test or doc-contract change. Build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-01 (UTC) QA run 111
- Last reviewed commit: cb0f23d (merged since 4001580: my run 110 log #748, Apple #749). #749 only adds iPad-size screenshot rendering to the macOS job in apple.yml (informational job); no source, QML, test or doc-contract change. Build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is the unviewed Accounts layout at 800x480 and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-01 (UTC) QA run 112
- Last reviewed commit: 82b7713 (merged since cb0f23d: adaptive pane fill #701, space weather rows #723, iPhone safe-area/map-menu/UIScene #697 #698 #718, macOS-15 runners #751, my run 111 log #750). Built main, 289/289 ctest pass; rendered light/dark at 800x480, 1024x600 and 1920x1080 and viewed them. Layouts fill panes with no clipping, except the item below.
- Opened: #753 (Solar wind stale footer elided at 800x480). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy and the adaptive pane work looks good on the Pi sizes. Remaining risk is elided footer text the truncation guard misses (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-01 (UTC) QA run 113
- Last reviewed commit: d4dde95 (merged since 82b7713: settings rewrite #714 with instant save, setup mode, collapsed groups and touch keyboard; solar wind footer fix #758 for #753; station card 800x480 #757; iPad header safe area #755; Satellites no-station #760; tvOS panes #736; CI #756). Built main; ctest 1 failure, `qml-settings-setup-1512x982` (Find button elided). Viewed the 800x480 and 1024x600 smoke renders.
- Opened: #762 (setup-mode Find button collapses to "..." at 1512x982). Closed: none (#753 not verified as fixed from renders; offline footers still elide, noted on #532 in #762). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is mostly healthy on the Pi sizes. The settings rewrite is large and landed with a failing local test, so watch Settings layouts closely.

## 2026-11-02 (UTC) QA run 114
- Last reviewed commit: bf8edd2 (merged since d4dde95: ~25 small fix PRs #764-#777 incl. HF path P.533 rating, Miles setting in hazard panes, Passes direction, eclipse countdown label, no-DX handling, weather loading, setup Find button #777). Built main; 333/333 ctest pass (the run 113 failure is fixed). Rendered and viewed 800x480 light, 1024x600 dark and 1920x1080 light: panes fill with no clipping; offline footers still elide at 800x480 (tracked in #532). PR diffs were not reviewed line by line.
- Opened: none. Closed: none (#762 already closed by #777, verified by the passing test). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes and the settings regression is resolved. Remaining risk is elided offline footers and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-02 (UTC) QA run 115
- Last reviewed commit: 10b38e8 (merged since bf8edd2: stale-index-age #778, my run 114 log #779). Built main; 333/333 ctest pass. #778 flags old SFI/Kp/X-ray readings by reading timestamp on Space weather, Bands and HF path; diff reviewed, tests added, no contract issue found. Screenshots not repeated (state text only changed).
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy on the Pi sizes. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-02 (UTC) QA run 116
- Last reviewed commit: 2a008ee (merged since 10b38e8: CI stapler-validate retry #780, my run 115 log #781). #780 only touches a workflow's retry logic; no source, QML, test or doc-contract change. Build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-02 (UTC) QA run 117
- Last reviewed commit: 24f46b2 (merged since 2a008ee: only my run 116 log #782). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-02 (UTC) QA run 118
- Last reviewed commit: d50cac0 (merged since 24f46b2: Apple TV stale-index-age #783, my run 117 log #784). #783 is tvOS-only (Swift panes plus the shared core `check_indices`, new `index_age` core test); the limits mirror the main app's swpc_parse.hpp, the DEBUG-only seed hook is absent from Release, no contract issue found. Linux main build and screenshots were not repeated (no Linux source or QML change).
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise; the SWPC age limits are now duplicated between the main app and the tvOS core.

## 2026-11-02 (UTC) QA run 119
- Last reviewed commit: 02be427 (merged since d50cac0: Apple TV HF bands Night heading #785, my run 118 log #786). #785 is tvOS-only (font 26 to 25 pt, spacing 6 to 10, DEBUG-only `-hcpSeedBandsAllGood` seed guarded by `#if DEBUG`, new UI test); no contract issue found. Linux build and screenshots were not repeated (no Linux source or QML change).
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 120
- Last reviewed commit: 65d3db2 (merged since 02be427: only my run 119 log #787). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 121
- Last reviewed commit: b092aa4 (merged since 65d3db2: only my run 120 log #788). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 122
- Last reviewed commit: f6c16cd (merged since b092aa4: only my run 121 log #789). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 123
- Last reviewed commit: 705b6d0 (merged since f6c16cd: only my run 122 log #790). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 124
- Last reviewed commit: c9f50b0 (merged since 705b6d0: only my run 123 log #791). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-03 (UTC) QA run 125
- Last reviewed commit: a9e20f5 (merged since c9f50b0: #793 Apple Find-in-the-sky manual device check doc, my run 124 log #792). Docs only, no source, QML or test change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 126
- Last reviewed commit: 2c320db (merged since a9e20f5: only my run 125 log #794). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 127
- Last reviewed commit: a467162 (merged since 2c320db: only my run 126 log #795). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 128
- Last reviewed commit: 0b55277 (merged since a467162: only my run 127 log #796). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 129
- Last reviewed commit: 7e0e224 (merged since 0b55277: #797 Apple starred-pass reminder sync, my run 128 log #798). #797 diff reviewed by reading only (iOS-only wiring in main.cpp, injectable schedule/cancel with a Linux regression test, signal/property names match PassesModel); no UI change, so screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 130
- Last reviewed commit: 93e05dc (merged since 7e0e224: only my run 128 and 129 log PRs #798 and #799). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-04 (UTC) QA run 131
- Last reviewed commit: 87e2b88 (merged since 93e05dc: only my run 130 log #800). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 132
- Last reviewed commit: cac4f4a (merged since 87e2b88: only my run 131 log #801). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 133
- Last reviewed commit: 37f1f89 (merged since cac4f4a: only my run 132 log #802). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 134
- Last reviewed commit: e1b5785 (merged since 37f1f89: only my run 133 log #803). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 135
- Last reviewed commit: 99d9faf (merged since e1b5785: only my run 134 log #804). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 136
- Last reviewed commit: 542284d (merged since 99d9faf: only my run 135 log #805). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-05 (UTC) QA run 137
- Last reviewed commit: e9b81b9 (merged since 542284d: only my run 136 log #806). No source, QML, test or doc change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-06 (UTC) QA run 138
- Last reviewed commit: dbfab57 (merged since e9b81b9: my run 137 log #807 and the astro run 73 log #808). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-06 (UTC) QA run 139
- Last reviewed commit: 73733db (merged since dbfab57: only my run 138 log #809). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-06 (UTC) QA run 140
- Last reviewed commit: a62dcfa (merged since 73733db: only my run 139 log #810). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-06 (UTC) QA run 141
- Last reviewed commit: 9aaf6f1 (merged since a62dcfa: Apple calibration hint #811 and #813 plus my run 140 log #812). Reviewed the diff: pure logic in apple_calibration.cpp is tested, the iOS accuracy mapping is approximate but reasonable, and no QML or widget change. Build and all 334 tests pass; screenshots not repeated as no UI changed.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise (the new hint is not yet surfaced in the finder UI).

## 2026-11-06 (UTC) QA run 142
- Last reviewed commit: 55a71ad (merged since 9aaf6f1: only my run 141 log #814). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-06 (UTC) QA run 143
- Last reviewed commit: fbb0060 (merged since 55a71ad: only my run 142 log #815). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 144
- Last reviewed commit: 9b9a141 (merged since fbb0060: only my run 143 log #816). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 145
- Last reviewed commit: cc8b11d (merged since 9b9a141: only my run 144 log #817). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 146
- Last reviewed commit: a6e27b4 (merged since cc8b11d: only my run 145 log #818). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 147
- Last reviewed commit: f546d91 (merged since a6e27b4: Apple sky finder QML exposure #819 and satellite-to-finder target bridge #821, plus my run 146 log #820). iOS-only plumbing with a Linux test; no Pi-visible UI change, so screenshots were not repeated.
- Opened: #822 (finder keeps a stale target after the satellite sets). Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 148
- Last reviewed commit: 87006b6 (merged since f546d91: Apple sky finder clear-target fix #825, plus agent/QA logs #823, #824). Diff read: `SkyFinder::clearTarget()` resets target, guidance and lock tracker, `sync()` calls it when no target, and the test now asserts the finder lock and guidance clear. Linux-only plumbing with no Pi-visible UI change, so screenshots were not repeated.
- Opened: none. Closed: #822 (verified fixed on main by #825; already closed). Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-07 (UTC) QA run 149
- Last reviewed commit: 9fc325c (merged since 87006b6: only agent logs #826 and #827). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 150
- Last reviewed commit: 346bcb2 (merged since 9fc325c: Apple SkyMarker #828 and SkyCamera #830, plus agent/QA logs). Diff read: marker projects finder target to screen, camera derives aspect-fill FOV from an injected source (0 = unavailable), finder gained targetChanged; all Linux-tested iOS plumbing, no credentials or network code, no Pi-visible UI change, so build and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 151
- Last reviewed commit: 3c1b24a (merged since 346bcb2: Apple SkyMarker pass-track projection #832, plus agent/QA logs #831, #833). Diff read: `SkyMarker::setTrack` projects az/el samples to screen, drops behind/off-screen samples and flags gaps, with a Linux regression test; no credentials or network code, no Pi-visible UI change, so build and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 152
- Last reviewed commit: 0fd2b76 (merged since 3c1b24a: Apple SkyTrackBridge #835, plus my run 151 log #834). Diff read: bridge feeds SkyMarker's pass polyline from the satellites model's `skyTrack` (property and `changed()` signal verified to exist in satellites_model.hpp), malformed samples are skipped, redraw only on a changed track, Linux regression test added; iOS-only, no credentials or network code, no Pi-visible UI change, so build and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 153
- Last reviewed commit: 69f070e (merged since 0fd2b76: only my run 152 log #836). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 154
- Last reviewed commit: a3be954 (merged since 69f070e: only agent logs #837 and #838). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-08 (UTC) QA run 155
- Last reviewed commit: f193e17 (merged since a3be954: only my run 154 log #839). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 156
- Last reviewed commit: 7068c8c (merged since f193e17: only my run 155 log #840). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 157
- Last reviewed commit: af007c4 (merged since 7068c8c: only agent logs #841 and #842). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 158
- Last reviewed commit: 99a6c91 (merged since af007c4: only agent logs #843 and #844). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 159
- Last reviewed commit: 5991b2f (merged since 99a6c91: only agent logs #845 and #846). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 160
- Last reviewed commit: aaedd85 (merged since 5991b2f: only my run 159 log #847). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-09 (UTC) QA run 161
- Last reviewed commit: 8ccdf30 (merged since aaedd85: only agent logs #848 and #849). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 162
- Last reviewed commit: b9b4dd4 (merged since 8ccdf30: Apple #850 sky-marker roll, #852 camera permission on demand, plus logs #848-#851). Diff read for contract issues (permission asked only when the camera is enabled, stale-answer epoch guard, roll maths and new regression tests); no weakened tests, secrets or QtWidgets. Apple-only code, so build and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 163
- Last reviewed commit: fcf8dbc (merged since b9b4dd4: only my run 162 log #853). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 164
- Last reviewed commit: 5bc42da (merged since fcf8dbc: only agent logs #854 and #855). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 165
- Last reviewed commit: 364d2d0 (merged since 5bc42da: only my run 164 log #856). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 166
- Last reviewed commit: f4453b3 (merged since 364d2d0: only agent logs #857 and #858). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-10 (UTC) QA run 167
- Last reviewed commit: 20eb0fb (merged since f4453b3: only my run 166 log #859). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 168
- Last reviewed commit: 74ba65d (merged since 20eb0fb: Apple #861 hides the Exit button on iOS via a `canQuit` context property, plus my run 167 log #860). Diff read: property is set on every platform in main.cpp, the only QML entry point, so no undefined-property risk; no secrets, QtWidgets or weakened tests. Apple-only behaviour, so build and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 169
- Last reviewed commit: 0d7f5ff (merged since 74ba65d: only my run 168 log #862 and astro agent log #863). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 170
- Last reviewed commit: 09b7262 (merged since 0d7f5ff: only my run 169 log #864). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 171
- Last reviewed commit: 49d0cfa (merged since 09b7262: only my run 170 log #865 and astro agent log #866). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 172
- Last reviewed commit: 04e0cc1 (merged since 49d0cfa: only my run 171 log #867 and astro agent log #868). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-11 (UTC) QA run 173
- Last reviewed commit: b46ff52 (merged since 04e0cc1: only my run 172 log #870 and astro agent log #869). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-12 (UTC) QA run 174
- Last reviewed commit: 0ff5171 (merged since b46ff52: only my run 173 log #871 and astro agent log #872). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-12 (UTC) QA run 175
- Last reviewed commit: 0f0e10c (merged since 0ff5171: #878 astro `--now` fixed-clock option for fixture-only tests (fixes #876), plus agent logs #874, #877 and my run 174 log #873). Reviewed the src/ui/main.cpp and cmake diff: `--now` requires `--fixtures` and a valid ISO time, exits 2 otherwise, so it cannot fake live data. Build is clean and ctest passes 337/337. Screenshots were not repeated since no QML or widget layout changed.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-12 (UTC) QA run 176
- Last reviewed commit: 7a5cdf3 (merged since 0f0e10c: only my run 175 log #879). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-12 (UTC) QA run 177
- Last reviewed commit: 48cbce0 (merged since 7a5cdf3: only my run 176 log #880). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-12 (UTC) QA run 178
- Last reviewed commit: 7ea810a (merged since 48cbce0: only my run 177 log #881). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 179
- Last reviewed commit: 58f2fe1 (merged since 7ea810a: only my run 178 log #882). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 180
- Last reviewed commit: d9041a7 (merged since 58f2fe1: only my run 179 log #883). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 181
- Last reviewed commit: 9f47100 (merged since d9041a7: only my run 180 log #884). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 182
- Last reviewed commit: 8b85b2b (merged since 9f47100: only my run 181 log #885). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 183
- Last reviewed commit: 4a2686d (merged since 8b85b2b: only my run 182 log #886). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-13 (UTC) QA run 184
- Last reviewed commit: 897563a (merged since 4a2686d: only my run 183 log #887 and the UI agent's run 77 log #888). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 185
- Last reviewed commit: 5a97886 (nothing merged since run 184's log #889). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 186
- Last reviewed commit: 5759884 (merged since 5a97886: only my run 185 log #890). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 187
- Last reviewed commit: 81184ee (merged since 5759884: only my run 186 log #891). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 188
- Last reviewed commit: 8786edd (merged since 81184ee: only my run 187 log #892). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 189
- Last reviewed commit: 8aea02f (merged since 8786edd: only my run 188 log #893). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-14 (UTC) QA run 190
- Last reviewed commit: 2d45938 (merged since 8aea02f: only my run 189 log #894). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-15 (UTC) QA run 191
- Last reviewed commit: 10cad56 (merged since 2d45938: only my run 189/190 logs #894/#895). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-15 (UTC) QA run 192
- Last reviewed commit: 690cd3c (merged since 10cad56: only my run 191 log #896). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and Apple/tvOS code Linux CI cannot exercise.

## 2026-11-15 (UTC) QA run 193
- Last reviewed commit: 272c32d (merged since 690cd3c: #897 my log, #898 1.0 freeze docs, #899 signed Pi updater (#546), #900 iOS launch-hang fix, #901 release signing pubkey). Build clean, ctest 338/338 pass; 800x480 and 1024x600 light/dark screenshots show no clipping, stale data honestly labelled.
- Reviewed: updater fails closed without a key, verifies Ed25519 signature, checksum, package/arch/version and rolls back; the release/image workflows check the same; the iOS fix has a regression guard. No contract violations found.
- Opened: none. Closed: none. Still open: #546 (updater code landed; closure needs a RELEASE_SIGNING_KEY secret plus a signed release, not verifiable on main), #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-15 (UTC) QA run 194
- Last reviewed commit: d06f3bd (merged since 272c32d: only my run 193 log #902). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-15 (UTC) QA run 195
- Last reviewed commit: c533813 (merged since d06f3bd: only my run 194 log #903). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-15 (UTC) QA run 196
- Last reviewed commit: 280ed98 (merged since c533813: only my run 195 log #904). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-16 (UTC) QA run 197
- Last reviewed commit: c03f341 (merged since 280ed98: only my run 196 log #905). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-16 (UTC) QA run 198
- Last reviewed commit: 61eaed4 (merged since c03f341: only my run 197 log #906). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour on the Pi. Remaining risk is elided offline footers (#532) and the signing secret not yet proven end to end.

## 2026-11-16 (UTC) QA run 199
- Last reviewed commit: 377ab04 (merged since 61eaed4: #907 iPhone landscape polish (safe area under the Dynamic Island, pane chooser, focus rings only after keys, QML layout-loop fixes) and my run 198 log #908). Build clean, ctest 344/344 pass; 800x480, 1024x600 and 1920x1080 light/dark screenshots show no clipping, stale data honestly labelled.
- Reviewed: #907 adds regression tests rather than weakening any; the iOS shim falls back to UIKit insets if Qt classes are missing; card `height: undefined` resets to implicit height. No contract violations found.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is healthy. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-16 (UTC) QA run 200
- Last reviewed commit: 7d05cfe (merged since 377ab04: only my run 198 and 199 logs #908, #909). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-16 (UTC) QA run 201
- Last reviewed commit: e3d97c6 (merged since 7d05cfe: only my run 200 log #910). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-16 (UTC) QA run 202
- Last reviewed commit: 832feaa (merged since e3d97c6: only my run 201 log #912). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 203
- Last reviewed commit: 2141235 (merged since 832feaa: #914 tvOS status row, docs only (WIDGETS.md, tvos log), and my run 202 log #913). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 204
- Last reviewed commit: 74fd24f (nothing merged since run 203's log #915). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 205
- Last reviewed commit: 13e8d9b (merged since 74fd24f: only my run 204 log #916). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 206
- Last reviewed commit: ba94ee5 (merged since 13e8d9b: only my run 205 log #917). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 207
- Last reviewed commit: 095e985 (merged since ba94ee5: only my run 206 log #918). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-17 (UTC) QA run 208
- Last reviewed commit: a76aa91 (merged since 095e985: only my run 207 log #919). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 209
- Last reviewed commit: 361bb82 (merged since a76aa91: only my run 208 log #920). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 210
- Last reviewed commit: 448429b (merged since 361bb82: only my run 209 log #921). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 211
- Last reviewed commit: 1fc9ffe (merged since 448429b: only my run 210 log #922). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 212
- Last reviewed commit: 7615e3f (merged since 1fc9ffe: only my run 211 log #923). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 213
- Last reviewed commit: 6e7c417 (merged since 7615e3f: only my run 212 log #924). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-18 (UTC) QA run 214
- Last reviewed commit: 13b85ce (merged since 6e7c417: only my run 213 log #925). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 215
- Last reviewed commit: 15c8b79 (merged since 13b85ce: only my run 214 log #926). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 216
- Last reviewed commit: b277cfd (merged since 15c8b79: only my run 215 log #927). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 217
- Last reviewed commit: 6caae81 (merged since b277cfd: only my run 216 log #928). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 218
- Last reviewed commit: 67a96f0 (merged since 6caae81: only my run 217 log #929). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 219
- Last reviewed commit: 0c0772d (merged since 67a96f0: only my run 218 log #930). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-19 (UTC) QA run 220
- Last reviewed commit: d24663e (merged since 0c0772d: only my run 219 log #931). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 221
- Last reviewed commit: 6c066c2 (merged since d24663e: only my run 220 log #932). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 222
- Last reviewed commit: bc99a01 (merged since 6c066c2: only my run 221 log #933). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 223
- Last reviewed commit: 6aa0721 (merged since bc99a01: only my run 222 log #934). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 224
- Last reviewed commit: 79838bb (merged since 6aa0721: only my run 222/223 logs #934, #935). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 225
- Last reviewed commit: 978385f (merged since 79838bb: only my run 224 log #936). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-20 (UTC) QA run 226
- Last reviewed commit: 48ee923 (merged since 978385f: only my run 225 log #937). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 227
- Last reviewed commit: 2fd0c9f (merged since 48ee923: only my run 226 log #938). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 228
- Last reviewed commit: df88a3f (merged since 2fd0c9f: only my run 227 log #939). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 229
- Last reviewed commit: 61664ea (merged since df88a3f: only my run 228 log #940). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 230
- Last reviewed commit: abe5dff (merged since 61664ea: only my run 229 log #941). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 231
- Last reviewed commit: bc2c3fa (merged since abe5dff: only my run 230 log #942). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-21 (UTC) QA run 232
- Last reviewed commit: 6f9fde2 (merged since bc2c3fa: only my run 231 log #943). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 233
- Last reviewed commit: 1678df1 (merged since 6f9fde2: only my run 232 log #944). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 234
- Last reviewed commit: a9b52bf (merged since 1678df1: only my run 233 log #945). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 235
- Last reviewed commit: 2b95052 (merged since a9b52bf: only my run 234 log #946). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 236
- Last reviewed commit: 9fb5b7c (merged since 2b95052: only my run 235 log #947). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 237
- Last reviewed commit: 2e2a845 (merged since 9fb5b7c: only my run 236 log #948). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-22 (UTC) QA run 238
- Last reviewed commit: 6ad4da7 (merged since 2e2a845: only my run 237 log #949). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 239
- Last reviewed commit: e6e8c16 (merged since 6ad4da7: only my run 238 log #950). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 240
- Last reviewed commit: a0e4d89 (merged since e6e8c16: only my run 239 log #951). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 241
- Last reviewed commit: 8c3295c (merged since a0e4d89: only my run 240 log #952). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 242
- Last reviewed commit: c730d1e (merged since 8c3295c: only my run 241 log #953). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 243
- Last reviewed commit: 782fcd5 (merged since c730d1e: only my run 242 log #954). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-23 (UTC) QA run 244
- Last reviewed commit: 782fcd5 (merged since: only my run 243 log #955). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 245
- Last reviewed commit: 5689c25 (merged since 782fcd5: only my run 243 and 244 logs #955, #956). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 246
- Last reviewed commit: dbf28b5 (merged since 5689c25: only my run 245 log #957). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 247
- Last reviewed commit: 863b893 (merged since dbf28b5: my run 246 log #958 and #959, a docs-only WIDGETS.md/ui.md update marking the station lat/long/grid row Done). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 248
- Last reviewed commit: 017fc7c (merged since 863b893: only my run 247 log #960). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 249
- Last reviewed commit: 029e758 (merged since 017fc7c: only my run 248 log #961). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-24 (UTC) QA run 250
- Last reviewed commit: 6449f03 (merged since 029e758: only my run 249 log #962). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 251
- Last reviewed commit: bcc8985 (merged since 6449f03: only my run 250 log #963). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 252
- Last reviewed commit: 95eb5a3 (merged since bcc8985: only my run 251 log #964). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 253
- Last reviewed commit: 3f5091f (merged since 95eb5a3: only my run 251/252 log PRs #964 and #965). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 254
- Last reviewed commit: 63eee62 (merged since 3f5091f: only my run 252/253 log PRs #965 and #966). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 255
- Last reviewed commit: e93f11b (merged since 63eee62: only my run 253/254 log PRs #966 and #967). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-25 (UTC) QA run 256
- Last reviewed commit: 6d725e2 (merged since e93f11b: only my run 255 log PR #968). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 257
- Last reviewed commit: 7e1bcfe (merged since 6d725e2: only my run 256 log PR #969). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 258
- Last reviewed commit: e22a3b1 (merged since 7e1bcfe: only my run 257 log PR #970). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 259
- Last reviewed commit: 5e8b0a5 (merged since e22a3b1: only my run 258 log PR #971). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 260
- Last reviewed commit: 35f6f3c (merged since 5e8b0a5: only my run 259 log PR #972). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 261
- Last reviewed commit: 7660270 (merged since 35f6f3c: only my run 260 log PR #973). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-26 (UTC) QA run 262
- Last reviewed commit: bd3fb76 (merged since 7660270: only my run 261 log PR #974). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 263
- Last reviewed commit: 32119fc (merged since bd3fb76: only my run 262 log PR #975). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 264
- Last reviewed commit: 3d20364 (merged since 32119fc: only my run 263 log PR #976). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 265
- Last reviewed commit: 980520d (merged since 3d20364: my run 264 log PR #977 and the UI agent log PR #978, docs only). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 266
- Last reviewed commit: 87bf180 (merged since 980520d: only my run 265 log PR #979). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 267
- Last reviewed commit: f29fd90 (merged since 87bf180: only my run 266 log PR #980). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-27 (UTC) QA run 268
- Last reviewed commit: f4b2c22 (merged since f29fd90: only my run 267 log PR #981). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 269
- Last reviewed commit: 0fd4067 (merged since f4b2c22: only my run 268 log PR #982). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 270
- Last reviewed commit: b8c8b28 (merged since 0fd4067: only my run 269 log PR #983). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 271
- Last reviewed commit: dac3a83 (merged since b8c8b28: my run 269 and 270 log PRs #983 and #984 only). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 272
- Last reviewed commit: 76a682e (merged since dac3a83: only my run 271 log PR #985). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 273
- Last reviewed commit: f71be14 (merged since 76a682e: only my run 272 log PR #986). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-28 (UTC) QA run 274
- Last reviewed commit: a3a6bac (merged since f71be14: only my run 273 log PR #987). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 275
- Last reviewed commit: 4ea9d6c (merged since a3a6bac: only my run 274 log PR #988). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 276
- Last reviewed commit: 4421e7d (merged since 4ea9d6c: my run 275 log PR #989 and the tvOS agent log PR #990, both docs only). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 277
- Last reviewed commit: 1c1a93d (merged since 4421e7d: only my run 276 log PR #991). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 278
- Last reviewed commit: 44cf870 (merged since 1c1a93d: only my run 277 log PR #992). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 279
- Last reviewed commit: d708bef (merged since 44cf870: only my run 278 log PR #993). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-29 (UTC) QA run 280
- Last reviewed commit: c678f51 (merged since d708bef: only my run 279 log PR #994). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 281
- Last reviewed commit: ec558e9 (merged since c678f51: only my run 280 log PR #995). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 282
- Last reviewed commit: e3d7dc5 (merged since ec558e9: only my run 281 log PR #996). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 283
- Last reviewed commit: c3cc969 (merged since e3d7dc5: only my run 282 log PR #997). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 284
- Last reviewed commit: 34caa93 (merged since c3cc969: only my run 283 log PR #998). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 285
- Last reviewed commit: 34caa93 (merged since: only my run 284 log PR #999). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-11-30 (UTC) QA run 286
- Last reviewed commit: b43a01e (merged since 34caa93: only my run 284 and 285 log PRs #999, #1000). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 287
- Last reviewed commit: 4eb006f (merged since b43a01e: only my run 286 log PR #1001). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 288
- Last reviewed commit: e7d3af5 (merged since 4eb006f: only my run 287 log PR #1002). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 289
- Last reviewed commit: 7dc53dc (merged since e7d3af5: only my run 288 log PR #1003). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 290
- Last reviewed commit: 25ffc65 (merged since 7dc53dc: only my run 289 log PR #1004). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 291
- Last reviewed commit: 3a9acc8 (merged since 25ffc65: only my run 290 log PR #1005). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-01 (UTC) QA run 292
- Last reviewed commit: 41409de (merged since 3a9acc8: only my run 291 log PR #1006). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 293
- Last reviewed commit: 1583b3a (merged since 41409de: only my run 292 log PR #1007). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 294
- Last reviewed commit: cf5f819 (merged since 1583b3a: only my run 293 log PR #1008). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 295
- Last reviewed commit: eb1a1d3 (merged since cf5f819: my run 294 log PR #1009 and tvOS agent log PR #1010). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 296
- Last reviewed commit: 39a126d (merged since eb1a1d3: only my run 295 log PR #1011). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 297
- Last reviewed commit: 471bfb5 (merged since 39a126d: only my run 296 log PR #1012). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-02 (UTC) QA run 298
- Last reviewed commit: 5540302 (merged since 471bfb5: only my run 297 log PR #1013). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-03 (UTC) QA run 299
- Last reviewed commit: 3247ecc (merged since 5540302: my run 298 log PR #1014 and tvOS agent log PR #1015). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-03 (UTC) QA run 300
- Last reviewed commit: 99cd127 (merged since 3247ecc: only my run 299 log PR #1016). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-03 (UTC) QA run 301
- Last reviewed commit: 46bc1a1 (merged since 99cd127: only my run 300 log PR #1017). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-03 (UTC) QA run 302
- Last reviewed commit: c8f6293 (merged since 46bc1a1: only my run 301 log PR #1018). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-03 (UTC) QA run 303
- Last reviewed commit: 6c4716f (merged since c8f6293: only my run 302 log PR #1019). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 304
- Last reviewed commit: eacf424 (merged since 6c4716f: only my run 303 log PR #1020). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 305
- Last reviewed commit: f93821f (merged since eacf424: my run 304 log PR #1021 and tvOS agent log PR #1022). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 306
- Last reviewed commit: f5422e1 (merged since f93821f: only my run 305 log PR #1023). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 307
- Last reviewed commit: ec22489 (merged since f5422e1: only my run 306 log PR #1024). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 308
- Last reviewed commit: 4c2ad01 (merged since ec22489: only my run 307 log PR #1025). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-04 (UTC) QA run 309
- Last reviewed commit: 07cde9d (merged since 4c2ad01: only my run 308 log PR #1026). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 310
- Last reviewed commit: 5824522 (merged since 07cde9d: my run 309 log PR #1027 and tvOS agent log PR #1028). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 311
- Last reviewed commit: bfd2a6b (merged since 5824522: only my run 310 log PR #1029). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 312
- Last reviewed commit: 5df060b (merged since bfd2a6b: my run 311 log PR #1030 and tvOS agent log PR #1031). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 313
- Last reviewed commit: 261dcdc (merged since 5df060b: only my run 312 log PR #1032). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 314
- Last reviewed commit: 4476464 (merged since 261dcdc: only my run 313 log PR #1033). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-05 (UTC) QA run 315
- Last reviewed commit: 17b2a3e (merged since 4476464: only my run 314 log PR #1034). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 316
- Last reviewed commit: 0c42eba (merged since 17b2a3e: my run 315 log PR #1035 and tvOS agent log PR #1036). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 317
- Last reviewed commit: 407c151 (merged since 0c42eba: my run 316 log PR #1037 and space agent log PR #1038). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 318
- Last reviewed commit: 084215b (merged since 407c151: only my run 317 log PR #1039). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 319
- Last reviewed commit: 2d2bc0e (merged since 084215b: only my run 318 log PR #1040). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 320
- Last reviewed commit: 3b534c3 (merged since 2d2bc0e: only my run 319 log PR #1041). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-06 (UTC) QA run 321
- Last reviewed commit: 8a51a18 (merged since 3b534c3: only my run 320 log PR #1042). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 322
- Last reviewed commit: 2e1f8f9 (merged since 8a51a18: my run 321 log PR #1043 and tvOS agent log PR #1044). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 323
- Last reviewed commit: 21242d1 (merged since 2e1f8f9: only my run 322 log PR #1045). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 324
- Last reviewed commit: 5203601 (merged since 21242d1: only my run 323 log PR #1046). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 325
- Last reviewed commit: be3b22d (merged since 5203601: only my run 324 log PR #1047). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 326
- Last reviewed commit: e70a351 (merged since be3b22d: only my run 325 log PR #1048). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-07 (UTC) QA run 327
- Last reviewed commit: c7b356b (merged since e70a351: only my run 326 log PR #1049). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 328
- Last reviewed commit: 5b9fd2f (merged since c7b356b: my run 327 log PR #1050 and tvOS agent log PR #1051). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 329
- Last reviewed commit: c125cd3 (merged since 5b9fd2f: only my run 328 log PR #1052). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 330
- Last reviewed commit: e40c3dd (merged since c125cd3: only my run 329 log PR #1053). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 331
- Last reviewed commit: 2289c9f (merged since e40c3dd: only my run 330 log PR #1054). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 332
- Last reviewed commit: 9c7df12 (merged since 2289c9f: only my run 331 log PR #1055). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-08 (UTC) QA run 333
- Last reviewed commit: 0fd9154 (merged since 9c7df12: only my run 332 log PR #1056). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 334
- Last reviewed commit: 8ff43f3 (merged since 0fd9154: only my run 333 log PR #1057). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 335
- Last reviewed commit: bb2922c (merged since 8ff43f3: only my run 334 log PR #1058). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 336
- Last reviewed commit: 48ecc67 (merged since bb2922c: my run 335 log PR #1059 and tvos run log PR #1060). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 337
- Last reviewed commit: a1f2fb3 (merged since 48ecc67: only my run 336 log PR #1061). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 338
- Last reviewed commit: 9af59b4 (merged since a1f2fb3: only my run 337 log PR #1062). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-09 (UTC) QA run 339
- Last reviewed commit: 15b3ad1 (merged since 9af59b4: only my run 338 log PR #1063). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 340
- Last reviewed commit: 5593951 (merged since 15b3ad1: only my run 339 log PR #1064). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 341
- Last reviewed commit: b8e8c5a (merged since 5593951: only my run 340 log PR #1065). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 342
- Last reviewed commit: 0fd1d9b (merged since b8e8c5a: only my run 341 log PR #1066). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 343
- Last reviewed commit: 889e13f (merged since 0fd1d9b: only my run 342 log PR #1067). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 344
- Last reviewed commit: 17748ec (merged since 889e13f: only my run 343 log PR #1068). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-10 (UTC) QA run 345
- Last reviewed commit: 93cb694 (merged since 17748ec: only my run 344 log PR #1069 and the Apple agent log PR #1070). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 346
- Last reviewed commit: af8d620 (nothing merged since run 345's own log PR #1071). No source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 347
- Last reviewed commit: 7750e57 (merged since af8d620: only my run 346 log PR #1072). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 348
- Last reviewed commit: 833588b (merged since 7750e57: only my run 347 log PR #1073). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 349
- Last reviewed commit: 19db56d (merged since 833588b: only my run 348 log PR #1074). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 350
- Last reviewed commit: f3b1338 (merged since 19db56d: only my run 349 log PR #1075). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-11 (UTC) QA run 351
- Last reviewed commit: d1f0e8f (merged since f3b1338: only my run 350 log PR #1076 and the UI agent log PR #1077). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 352
- Last reviewed commit: e9b5d66 (merged since d1f0e8f: only my run 351 log PR #1078). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 353
- Last reviewed commit: 2e6a724 (merged since e9b5d66: only my run 352 log PR #1079). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 354
- Last reviewed commit: ac4f1fc (merged since 2e6a724: only my run 353 log PR #1080). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 355
- Last reviewed commit: 5b116ee (merged since ac4f1fc: only my run 354 log PR #1081). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 356
- Last reviewed commit: 8886615 (merged since 5b116ee: only my run 355 log PR #1082). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-12 (UTC) QA run 357
- Last reviewed commit: 2101548 (merged since 8886615: only my run 356 log PR #1083). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 358
- Last reviewed commit: 6329977 (merged since 2101548: only my run 357 log PR #1084). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 359
- Last reviewed commit: 73b7346 (merged since 6329977: only my run 358 log PR #1085). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 360
- Last reviewed commit: 2e46d6c (merged since 73b7346: only my run 359 log PR #1086). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 361
- Last reviewed commit: e42bc82 (merged since 2e46d6c: my run 360 log PR #1087 and the tvos agent log PR #1088). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 362
- Last reviewed commit: 77ea539 (merged since e42bc82: my run 361 log PR #1089 and the apple agent log PR #1090). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-13 (UTC) QA run 363
- Last reviewed commit: aecc500 (merged since 77ea539: my run 362 log PR #1091 and the ui agent log PR #1092). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 364
- Last reviewed commit: 8b73023 (merged since aecc500: only my run 363 log PR #1093). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 365
- Last reviewed commit: d515a31 (merged since 8b73022: only my run 364 log PR #1094). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 366
- Last reviewed commit: f1e881f (merged since d515a31: only my run 365 log PR #1095). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 367
- Last reviewed commit: 185e7af (merged since f1e881f: only my run 366 log PR #1096). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 368
- Last reviewed commit: a967c42 (merged since 185e7af: only my run 367 log PR #1097). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-14 (UTC) QA run 369
- Last reviewed commit: 7126b06 (merged since a967c42: only my run 368 log PR #1098). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 370
- Last reviewed commit: 7539d13 (merged since 7126b06: only my run 369 log PR #1099). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 371
- Last reviewed commit: 808416e (merged since 7539d13: my run 370 log PR #1100 plus apple and tvos agent-log PRs #1101, #1102). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 372
- Last reviewed commit: 0a07e76 (merged since 808416e: only my run 371 log PR #1103). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 373
- Last reviewed commit: 7ba77c2 (merged since 0a07e76: only my run 372 log PR #1104). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 374
- Last reviewed commit: fad60fe (merged since 7ba77c2: only my run 373 log PR #1105). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-15 (UTC) QA run 375
- Last reviewed commit: c29aef8 (merged since fad60fe: only my run 374 log PR #1106). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 376
- Last reviewed commit: 440da7a (merged since c29aef8: only my run 375 log PR #1107). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 377
- Last reviewed commit: 6accabc (merged since 440da7a: my run 376 log PR #1108 and ui agent-log PR #1109). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 378
- Last reviewed commit: 49095e8 (merged since 6accabc: my run 377 log PR #1110 and space agent-log PR #1111). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 379
- Last reviewed commit: d7a4c1d (merged since 49095e8: my run 378 log PR #1112 and ui agent-log PR #1113). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 380
- Last reviewed commit: 5f7b0d4 (merged since d7a4c1d: my run 379 log PR #1114 and apple agent-log PR #1115). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-16 (UTC) QA run 381
- Last reviewed commit: be44b8f (merged since 5f7b0d4: only my run 380 log PR #1116). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 382
- Last reviewed commit: 750541d (merged since be44b8f: only my run 381 log PR #1117). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 383
- Last reviewed commit: ddbf1db (merged since 750541d: only my run 382 log PR #1118). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 384
- Last reviewed commit: 8fe7c73 (merged since ddbf1db: only my run 383 log PR #1119). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 385
- Last reviewed commit: 346e825 (merged since 8fe7c73: my run 384 log PR #1120 and ui agent-log PR #1121). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 386
- Last reviewed commit: 7f0111c (merged since 346e825: my run 385 log PR #1122 and ui agent-log PR #1123). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-17 (UTC) QA run 387
- Last reviewed commit: b181378 (merged since 7f0111c: only my run 386 log PR #1124). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 388
- Last reviewed commit: 416acba (merged since b181378: only my run 387 log PR #1125). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 389
- Last reviewed commit: ad0d139 (merged since 416acba: my run 388 log PR #1126 and tvos agent-log PR #1127). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 390
- Last reviewed commit: 5b674dd (merged since ad0d139: only my run 389 log PR #1128). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 391
- Last reviewed commit: 330cd0e (merged since 5b674dd: my run 390 log PR #1129 and apple agent-log PR #1130). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 392
- Last reviewed commit: 60309c0 (merged since 330cd0e: my run 391 log PR #1131 and space agent-log PR #1132). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-18 (UTC) QA run 393
- Last reviewed commit: ce238c1 (merged since 60309c0: only my run 392 log PR #1133). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 394
- Last reviewed commit: ffaf942 (merged since ce238c1: only my run 393 log PR #1134). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 395
- Last reviewed commit: 07adc24 (merged since ffaf942: my run 394 log PR #1135 and apple agent-log PR #1136). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 396
- Last reviewed commit: 50aaa92 (merged since 07adc24: my run 395 log PR #1137 and tvos agent-log PR #1138). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 397
- Last reviewed commit: 98d44f8 (merged since 50aaa92: only my run 396 log PR #1139). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 398
- Last reviewed commit: 8c02835 (merged since 98d44f8: only my run 397 log PR #1140). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-19 (UTC) QA run 399
- Last reviewed commit: 6920b9b (merged since 8c02835: my run 398 log PR #1141 and ui agent-log PRs #1142, #1144 and space agent-log PR #1143). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 400
- Last reviewed commit: 84f2bfb (merged since 6920b9b: only my run 399 log PR #1145). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 401
- Last reviewed commit: 24890a3 (merged since 84f2bfb: my run 400 log PR #1146 and ui agent-log PR #1147). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 402
- Last reviewed commit: 7d1af84 (merged since 24890a3: only my run 401 log PR #1148). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 403
- Last reviewed commit: e3218b4 (merged since 7d1af84: my run 402 log PR #1149 and ui agent-log PR #1150). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 404
- Last reviewed commit: 63851b7 (merged since e3218b4: only my run 403 log PR #1151). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-20 (UTC) QA run 405
- Last reviewed commit: 1764692 (merged since 63851b7: only my run 404 log PR #1152). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 406
- Last reviewed commit: 8196514 (merged since 1764692: only my run 405 log PR #1153). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 407
- Last reviewed commit: f1bd293 (merged since 8196514: my run 406 log PR #1154 and space agent-log PR #1155). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 408
- Last reviewed commit: 10cdede (merged since f1bd293: my run 407 log PR #1156 and ui agent-log PR #1157). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 409
- Last reviewed commit: 9fc516e (merged since 10cdede: my run 408 log PR #1158 and tvos agent-log PR #1159). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 410
- Last reviewed commit: 7978190 (merged since 9fc516e: my run 409 log PR #1160 and apple agent-log PR #1161). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-21 (UTC) QA run 411
- Last reviewed commit: 294dccc (merged since 7978190: my run 410 log PR #1162 and ui agent-log PR #1164). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 412
- Last reviewed commit: d72f6bf (merged since 294dccc: my run 411 log PR #1165 and ui agent-log PR #1166). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 413
- Last reviewed commit: d5b7e5e (merged since d72f6bf: only my run 412 log PR #1167). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 414
- Last reviewed commit: 8c721ab (merged since d5b7e5e: only my run 413 log PR #1168). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 415
- Last reviewed commit: a8962a6 (merged since 8c721ab: only my run 414 log PR #1169). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 416
- Last reviewed commit: 954ec9b (merged since a8962a6: my run 415 log PR #1170 and space agent no-op log PR #1171). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-22 (UTC) QA run 417
- Last reviewed commit: 1930733 (merged since 954ec9b: my run 416 log PR #1172 and space agent no-op log PR #1173). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 418
- Last reviewed commit: 688d573 (merged since 1930733: only my run 417 log PR #1174). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 419
- Last reviewed commit: 8168122 (merged since 688d573: my run 418 log PR #1175 and space agent no-op log PR #1176). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 420
- Last reviewed commit: 4c522b2 (merged since 8168122: only my run 419 log PR #1177). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 421
- Last reviewed commit: d96cbc6 (merged since 4c522b2: my run 420 log PR #1178 and apple agent log PR #1179). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 422
- Last reviewed commit: e339c28 (merged since d96cbc6: my run 421 log PR #1180 and apple agent log PR #1181). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-23 (UTC) QA run 423
- Last reviewed commit: bc45ce8 (merged since e339c28: only my run 422 log PR #1182). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 424
- Last reviewed commit: b59ca3b (merged since bc45ce8: only my run 423 log PR #1183). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 425
- Last reviewed commit: 1657ced (merged since b59ca3b: my run 424 log PR #1184 and apple agent log PR #1185). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 426
- Last reviewed commit: 37e2d3c (merged since 1657ced: my run 425 log PR #1186 and tvos agent log PR #1187). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 427
- Last reviewed commit: b214680 (merged since 37e2d3c: my run 426 log PR #1188 and ui agent log PR #1189). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 428
- Last reviewed commit: 2e50925 (merged since b214680: only my run 427 log PR #1190). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-24 (UTC) QA run 429
- Last reviewed commit: 8aec2c9 (merged since 2e50925: only my run 428 log PR #1191). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 430
- Last reviewed commit: 661e9e3 (merged since 8aec2c9: only my run 429 log PR #1192). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 431
- Last reviewed commit: 596225b (merged since 661e9e3: only my run 430 log PR #1193). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 432
- Last reviewed commit: 4396b65 (merged since 596225b: only my run 431 log PR #1194). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 433
- Last reviewed commit: 8d8d56a (merged since 4396b65: only my run 432 log PR #1195). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 434
- Last reviewed commit: 963b511 (merged since 8d8d56a: my run 433 log PR #1196 and two Apple agent log PRs #1197, #1198). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-25 (UTC) QA run 435
- Last reviewed commit: ac9db6e (merged since 963b511: my run 434 log PR #1199 and Apple agent log PR #1200). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 436
- Last reviewed commit: ed9e69c (merged since ac9db6e: only my run 435 log PR #1201). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 437
- Last reviewed commit: 1b05f37 (merged since ed9e69c: my run 436 log PR #1202 and agent log PRs #1203, #1204, #1205). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 438
- Last reviewed commit: 22713b0 (merged since 1b05f37: my run 437 log PR #1206 and tvOS agent log PR #1207). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 439
- Last reviewed commit: 25953b2 (merged since 22713b0: my run 438 log PR #1208 and Apple agent log PR #1209). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 440
- Last reviewed commit: f9a3f69 (merged since 25953b2: only my run 439 log PR #1210). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-26 (UTC) QA run 441
- Last reviewed commit: 4ba730c (merged since f9a3f69: only my run 440 log PR #1211). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 442
- Last reviewed commit: 3f9d222 (merged since 4ba730c: only my run 441 log PR #1212). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 443
- Last reviewed commit: 95dbd4b (merged since 3f9d222: my run 442 log PR #1213 and Apple agent log PR #1214). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 444
- Last reviewed commit: 8cc7039 (merged since 95dbd4b: only my run 443 log PR #1215). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 445
- Last reviewed commit: b5eb711 (merged since 8cc7039: only my run 444 log PR #1216). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 446
- Last reviewed commit: dc2abdd (merged since b5eb711: my run 445 log PR #1217, space agent log PR #1218, tvOS agent log PR #1219). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-27 (UTC) QA run 447
- Last reviewed commit: d73ce92 (merged since dc2abdd: only my run 446 log PR #1220). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 448
- Last reviewed commit: f4b6225 (merged since d73ce92: only my run 447 log PR #1221). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 449
- Last reviewed commit: ef1d127 (merged since f4b6225: my run 448 log PR #1222 and space agent no-op log PR #1223). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 450
- Last reviewed commit: 7de2304 (merged since ef1d127: my run 449 log PR #1224 and ui agent no-op log PR #1225). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 451
- Last reviewed commit: f5b9c28 (merged since 7de2304: only my run 450 log PR #1226). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 452
- Last reviewed commit: 7719822 (merged since f5b9c28: only my run 451 log PR #1227). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-28 (UTC) QA run 453
- Last reviewed commit: 497dc30 (merged since 7719822: my run 452 log PR #1228, apple log PR #1229, tvos log PR #1230). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 454
- Last reviewed commit: 08ea46d (merged since 497dc30: only my run 453 log PR #1231). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 455
- Last reviewed commit: 9c7df96 (merged since 08ea46d: my run 454 log PR #1232, apple log PR #1233, tvos log PR #1234). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 456
- Last reviewed commit: 432f3be (merged since 9c7df96: only my run 455 log PR #1235). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 457
- Last reviewed commit: bcf2865 (merged since 432f3be: my run 456 log PR #1236, tvos log PR #1237). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 458
- Last reviewed commit: feb1772 (merged since bcf2865: my run 457 log PR #1238, ui log PR #1239). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-29 (UTC) QA run 459
- Last reviewed commit: 75f30eb (merged since feb1772: my run 458 log PR #1240, ui log PR #1241). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-30 (UTC) QA run 460
- Last reviewed commit: 1627cfb (merged since 75f30eb: only my run 459 log PR #1242). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-30 (UTC) QA run 461
- Last reviewed commit: c19d614 (merged since 1627cfb: only my run 460 log PR #1243). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-30 (UTC) QA run 462
- Last reviewed commit: 0b3c4dc (merged since c19d614: my run 461 log PR #1244, ui log PR #1245, apple log PR #1246). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-30 (UTC) QA run 463
- Last reviewed commit: 00f3e25 (merged since 0b3c4dc: only my run 462 log PR #1247). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-30 (UTC) QA run 464
- Last reviewed commit: fab155b (merged since 00f3e25: my run 463 log PR #1248, space no-op log PR #1249). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 465
- Last reviewed commit: 06026c6 (merged since fab155b: qa run 464 log PRs #1250 and #1252, apple log PR #1251). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 466
- Last reviewed commit: 582d38d (merged since 06026c6: my run 465 log PR #1253, apple log PR #1254, tvos log PR #1255). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 467
- Last reviewed commit: 4dcbb63 (merged since 582d38d: my run 466 log PR #1256, ui log PR #1257). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 468
- Last reviewed commit: dd1f0cf (merged since 4dcbb63: only my run 467 log PR #1258). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 469
- Last reviewed commit: f4c83d6 (merged since dd1f0cf: only my run 468 log PR #1259). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2026-12-31 (UTC) QA run 470
- Last reviewed commit: ea0fa46 (merged since f4c83d6: my run 469 log PR #1260, ui log PR #1261). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 471
- Last reviewed commit: 32ffc372 (merged since ea0fa46: my run 470 log PR #1262, ui log PR #1263, tvos log PR #1264). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 472
- Last reviewed commit: 8c3acda1 (merged since 32ffc372: my run 471 log PR #1265, apple log PR #1266, ui log PR #1267). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 473
- Last reviewed commit: 2ee7f12 (merged since 8c3acda1: my run 472 log PR #1268, ui log PR #1269). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 474
- Last reviewed commit: 0967419 (merged since 2ee7f12: my run 473 log PR #1270, ui log PR #1271). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 475
- Last reviewed commit: 5ae659d (merged since 0967419: my run 474 log PR #1272, apple log PR #1273). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-01 (UTC) QA run 476
- Last reviewed commit: b5c4cdc (merged since 5ae659d: my run 475 log PR #1274, tvos log PR #1275). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-02 (UTC) QA run 477
- Last reviewed commit: 83ffe0e3 (merged since b5c4cdc: my run 476 log PR #1276 only). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-02 (UTC) QA run 478
- Last reviewed commit: a8cbe48 (merged since 83ffe0e3: my run 477 log PR #1277, apple log PR #1278). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-02 (UTC) QA run 479
- Last reviewed commit: 4b965c0 (merged since a8cbe48: my run 478 log PR #1279, tvos log PR #1280). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-02 (UTC) QA run 480
- Last reviewed commit: 3cd7a1d (merged since 4b965c0: my run 479 log PR #1281 only). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.

## 2027-01-02 (UTC) QA run 481
- Last reviewed commit: e1f1374 (merged since 3cd7a1d: my run 480 log PR #1282, space log PR #1283, ui log PR #1284). Docs-only; no source, QML, test or workflow change, so build, tests and screenshots were not repeated.
- Opened: none. Closed: none. Still open: #546, #531, #532, #527, #526, #521, #513 plus the owner-input issues.
- Health: main is unchanged in behaviour since the run 199 review. Remaining risk is elided offline footers (#532), the signing secret not yet proven end to end, and the iOS safe-area shim being untestable off-device.
