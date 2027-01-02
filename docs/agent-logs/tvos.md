# Agent log: tvos

Newest entries at the bottom. One entry per run: date UTC, what merged (PR links), what is next, anything blocked.

## 2026-10-14 (first run)
- No qa issues for area I; no PRs of mine open.
- Backlog 1: wrote docs/apple-tv.md (architecture, Qt-free shim options, screens, caching, App Store notes, estimate) and the area I section in WIDGETS.md. Opened "Owner input needed: Apple TV design review".
- Next: item 2 (tvos.yml) which does not depend on the design decisions.

## 2026-10-14 (second run)
- Backlog 2: added .github/workflows/tvos.yml (macos-14: host build + tests, tvOS Simulator cross build, tests run via simctl spawn) and a standalone Qt-free cmake/TvOSCore project + cmake/TvOSToolchain.cmake. Shared CMake untouched (no option needed yet). Linux verified natively: 5/5 core tests pass.
- Issue #157 still has no owner reply. Next: item 3 needs the Qt-free SWPC parser port (blocked on #157 answer 1/4); will proceed once answered.

## 2026-10-14 (third run)
- Owner approved all four design recommendations on #157 (compat layer, TV panes, iCloud KVS settings, HCP_CORE_WITHOUT_QT). Design PR and tvos.yml already merged.
- Backlog 3 prep: Qt-free SWPC port in apple/tvos/Core (strict JSON reader + Kp/flux/X-ray parsers, ISO time). Tested on the same real NOAA fixtures as the Qt oracle; added to the standalone TvOSCore build (6/6 pass on Linux). Other areas' parsers untouched, so no shared CMake option was needed yet.
- Next: SwiftUI app target (Space weather + clock) with C bridge to this core and Simulator screenshot artifact.

## 2026-10-14 (fourth run)
- Backlog 3: C ABI (`apple/tvos/Core/hcpcore.h/.cpp`, tested on Linux 7/7), SwiftUI app shell (UTC clock + Kp / solar flux / X-ray cards with Stale/Offline labels, honest User-Agent, NOAA attribution), `project.yml` for XcodeGen, and an `app` job in tvos.yml that builds for the Simulator, launches, and uploads a screenshot artifact.
- Swift/Xcode could not be run in the Linux sandbox; the first tvos.yml run on the PR is the real check and may need follow-up fixes.
- Next: fix any CI findings, then item 4 (panes, map, settings).

## 2026-10-14 (fifth run)
- Main's tvOS CI green (app shell merged as #274). Backlog 4, first slice: Qt-free solar wind parser (`solarwind.cpp`, same fixtures/rules as the Qt oracle), C ABI, and two new cards (solar wind speed, IMF Bz) in the SwiftUI dashboard with Stale/Offline labels. Core tests 8/8 on Linux; Swift verified only by the tvos.yml run on the PR.
- Next: sun/moon card from the shared solar_position code, then satellites/quakes panes.

## 2026-10-15
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: C ABI for the shared offline solar position (`hcp_subsolar_point`, `hcp_sun_elevation`, tested on Linux 8/8, zero warnings) and a Sun card (subsolar point, computed on device, no Stale state because it needs no network).
- Swift verified only by the tvos.yml run on the PR.
- Next: moon/sun rise-set for the observer once settings (location via iCloud KVS) exist; satellites and quakes panes.

## 2026-10-15 (second run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: station locator. C ABI `hcp_locator_center` over the shared Maidenhead decoder (tested on Linux 8/8, zero warnings), `StationStore` (iCloud key-value store with UserDefaults mirror, per the approved design) and a "Sun at your station" card (on-device elevation, no Stale state) with a locator text field.
- Swift verified only by the tvos.yml run on the PR.
- Next: sun/moon rise-set at the station, satellites and quakes panes.

## 2026-10-15 (third run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: sun/moon rise-set at the station. C ABI `hcp_next_sun_event`, `hcp_next_moon_event`, `hcp_moon_phase` over the Qt-free shared `astro_sun`/`astro_moon` (added to the standalone TvOSCore build; tested on Linux 8/8, zero warnings). Station card now shows next sunrise/sunset, moonrise/moonset (UTC) and Moon phase, all on device, never stale.
- Swift verified only by the tvos.yml run on the PR.
- Next: satellites and quakes panes (need Qt-free TLE / USGS parsers).

## 2026-10-15 (fourth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: Qt-free USGS quakes parser (`quakes.cpp`, same fixture/rules as the Qt oracle), C ABI (`hcp_quakes_parse`, strongest index, magnitude class), tested on Linux 9/9, zero warnings. New "Earthquakes M2.5+" card (strongest + 5 most recent) with Stale/Offline labels and USGS attribution.
- Swift verified only by the tvos.yml run on the PR.
- Next: satellites pane (needs a Qt-free TLE parser + SGP4 port), settings.

## 2026-10-15 (fifth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: satellites core. The shared `astro_satellite` (TLE parser + vendored SGP4) is already Qt-free, so it joins the standalone TvOSCore build (SGP4 third-party warnings silenced for that file only). C ABI `hcp_tle_count`, `hcp_tle_name`, `hcp_sat_state` (sub-point, az/el/range, range rate, sunlit, TLE epoch so the UI can flag old elements). Tested on Linux 9/9, zero warnings. No Swift changes this run.
- Next: Swift satellites pane (CelesTrak/AMSAT TLE fetch with Stale label by TLE epoch age; needs allowlist check), settings.

## 2026-10-15 (sixth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: Swift satellites card. `SatelliteStore` fetches CelesTrak amateur TLEs (<= every 12 h, cached in Caches, honest User-Agent), the shared SGP4 core propagates on device; the card lists the 5 highest satellites above the horizon at the station with az/el/range/eclipse. Labels: STALE ELEMENTS when TLE epoch > 14 days, OFFLINE when the fetch is > 2 days old or absent. CelesTrak attribution added.
- Swift verified only by the tvos.yml run on the PR.
- Next: settings (pane selection), map with shared overlay data.

## 2026-10-15 (seventh run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: pane settings. `PaneStore` (iCloud key-value store + UserDefaults mirror) hides/shows the five panes; a "Panes..." button opens a toggle sheet. Swift only, no core change; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: map with shared overlay data (needs the shared land/overlay data Qt-free).

## 2026-10-15 (eighth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: world map. C ABI over the shared Qt-free coastline table (`hcp_coast_part_count`, `hcp_coast_part`, `hcp_coast_points`; tested on Linux 9/9, zero warnings) and a SwiftUI Canvas `MapCard` (coastlines, day/night terminator, subsolar point, station marker; all on device, never stale) plus a "World map" pane toggle. Natural Earth attribution added.
- Swift verified only by the tvos.yml run on the PR.
- Next: map overlays (quakes, satellite sub-points) only while their store is live; DE/DX preset views; land fill.

## 2026-10-16
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: map overlays. Quakes (USGS, ring radius by magnitude) are drawn only while the feed is live (< 15 min old); satellite sub-points (shared SGP4) only while the TLE fetch is < 2 days old. Both labelled in the map caption. Swift only; core already exposed lat/lon.
- Swift verified only by the tvos.yml run on the PR.
- Next: land fill, DE/DX preset views.

## 2026-10-16 (second run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: map regional preset. Select on the map toggles World / Regional (±45° lon, ±22.5° lat around the station; needs a locator, else stays on world). Night polygon drawn at ±360° offsets so windows straddling the antimeridian work; wrapped coastline segments dropped. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: land fill, DX preset (target locator).

## 2026-10-16 (third run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: map land fill. Closed coastline rings that do not cross the antimeridian or a regional window edge are filled dark green under the outlines; the rest stay outline-only. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: DX preset (target locator).

## 2026-10-16 (fourth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: map DX preset. New `dxLocator` (iCloud KVS + UserDefaults) with a settings field; Select cycles World -> DE -> DX, skipping views whose locator is unset; DX target drawn as a white ring. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: detail views per card, remaining panes from the design doc.

## 2026-10-16 (fifth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: quake detail view. Select on the quake card opens a sheet listing up to 40 quakes, strongest first, with age, Stale/Offline label and USGS attribution. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: detail views for satellites (pass list) and space weather.

## 2026-10-16 (sixth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: satellite detail view. Select on the satellite card opens a sheet listing every satellite above the horizon (up to 40) with TLE age, Stale/Offline labels and CelesTrak attribution. `visibleCached` gained a `limit` key. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: space weather detail view.

## 2026-10-16 (seventh run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: space weather detail view. Select on any of the five SWPC cards opens a sheet listing Kp, flux, X-ray, wind and Bz with observed time, fetch time and Stale/Offline labels, plus SWPC attribution. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: remaining panes from the design doc, any owner feedback on the design review.

## 2026-10-16 (eighth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: HF band outlook card. Qt-free port of `hf_outlook` (`Core/bands.cpp`, C ABI `hcp_hf_outlook`) with the Qt test expectations as the oracle; card driven by live SFI and Kp (A index is not fetched on TV, so only the Kp storm rule applies, stated on the card). Hidden when inputs are offline; Stale/Offline labels follow the older input. New pane toggle.
- Host core tests pass on Linux; Swift verified only by the tvos.yml run on the PR.
- Next: weather (Open-Meteo) and tropical storms (NHC) panes.

## 2026-10-17
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: weather at the station. Qt-free port of the Open-Meteo `current` parser (`Core/weather.cpp`, C ABI `hcp_weather_parse`) with the Qt fixture and cases as the oracle; `LocalWeatherStore` fetches for the operator's locator every 15 min, drops another place's reading when the locator changes, and the card shows Stale/Offline or "Set your locator" instead of guessing. New pane toggle, Open-Meteo attribution.
- Host core tests pass on Linux; Swift verified only by the tvos.yml run on the PR.
- Next: tropical storms (NHC) pane.

## 2026-10-17 (second run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: tropical storms (NHC). Qt-free port of the `CurrentStorms.json` index parser (`Core/storms.cpp`, C ABI `hcp_storms_parse`) with the Qt fixtures as the oracle; `StormStore` polls every 30 min; the card lists up to four storms strongest first, says "No active storms" only after a successful fetch, else No data / Stale / Offline. Forecast tracks (TCM text) are not ported. New pane toggle, NHC attribution.
- Host core tests pass on Linux; Swift verified only by the tvos.yml run on the PR.
- Next: remaining panes from the design doc, any owner feedback on the design review.

## 2026-10-17 (third run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: page navigation. Panes were one tall column that cannot fit 1080p, so they are grouped into four pages (map / solar / sky / hazards); Play/Pause steps to the next page that still has a visible pane, and an opt-in "auto-rotate every 20 s" setting (off by default, per the design doc) is saved locally. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: remaining panes from the design doc, any owner feedback on the design review.

## 2026-10-17 (fourth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: burn-in and idle protection from the design doc. The dashboard disables the idle timer while shown and drifts the layout 1 pt per minute around a ±4 pt ring (inside the title-safe margins). The dim-after-N-hours option is not done.
- Swift only; Linux build unaffected. Swift verified only by the tvos.yml run on the PR.
- Next: dim-after-N-hours option, any owner feedback on the design review.

## 2026-10-17 (fifth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Backlog 4 slice: dim-after-N-hours option from the design doc. Settings picker (Never/2/4/8 h, default Never, saved locally); after that long without remote input the dashboard drops to 25 % opacity and any remote press restores it. Data keeps refreshing while dimmed. Swift only; Linux build unaffected.
- Swift verified only by the tvos.yml run on the PR.
- Next: any owner feedback; remaining design-doc items (pane polish).

## 2026-10-17 (sixth run)
- Main's tvOS CI green; no open PR of mine, no [I] qa issues. Reviewed the design doc against the code: every approved pane, iCloud KVS settings, attribution, burn-in protection and page navigation are in. The doc header and the WIDGETS row still said "awaiting owner review" although #157 was approved and closed on 2026-10-14; docs-only PR to correct them.
- Not done: tropical-storm forecast tracks (TCM text), signing/TestFlight (owner approval on #58 needed), real-device checks (no Xcode in the sandbox).
- Next: nothing blocking; only pane polish remains unless the owner asks for more.

## 2026-11-17
- Main's tvOS CI green (run 818); no open PR of mine, no [I] qa issues. Backlog 4 is complete apart from storm forecast tracks and signing (#58). Docs-only: WIDGETS row 3 still said "first CI run pending"; now marked done.
- Next: nothing blocking; only pane polish unless the owner asks for more.

## 2026-11-29
- Main's tvOS CI green (run 818, latest); no open PR of mine, no [I] qa issues. Backlog is complete apart from storm forecast tracks and signing/TestFlight (#58, owner approval needed; #911 reports Apple agreement acceptance pending). No code change this run.
- Next: nothing blocking; pane polish only unless the owner asks for more.

## 2026-12-02
- Main's tvOS CI green (run 818, latest); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 Apple agreement acceptance pending, owner action). No code change this run.
- Next: nothing blocking; pane polish only unless the owner asks for more.

## 2026-12-03
- Main's tvOS CI green (run 818, latest); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 Apple agreement acceptance still open, owner action). No code change this run.
- Next: nothing blocking; pane polish only unless the owner asks for more.

## 2026-12-04
- Main's tvOS CI green (run 818, latest); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 Apple agreement acceptance still open, owner action). No code change this run.
- Next: nothing blocking; pane polish only unless the owner asks for more.

## 2026-12-05
- Main's tvOS CI green (run 818, latest); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change this run.
- Next: nothing blocking; pane polish only unless the owner asks for more.

## 2026-12-05 (second run)
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-06
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-07
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-08
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine (#682 is a release/ branch, not mine, left alone), no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-09
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-13
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-15
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-18
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-19
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine (#682 is a release/ branch, not mine, left alone), no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-21
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine (#682 is a release/ branch, not mine, left alone), no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-24
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-26
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-27
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-28
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-29
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine (#682 is a release/ branch, not mine), no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-29 (second run)
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2026-12-31
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2027-01-01
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2027-01-01 (second run)
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2027-01-02
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.

## 2027-01-02 (second run)
- Main's tvOS CI green (run 818, latest; no tvOS-path changes since); no open PR of mine, no [I] qa issues. Backlog complete apart from storm forecast tracks and signing/TestFlight (#58; #911 still open, owner action). No code change.
- Next: nothing blocking.
