# Changelog

## 4.33.3
- Fixed `FlightAware page (no flight data)` after switching to Patchright: `page.evaluate()` now runs with `isolated_context=False` (in the page's Main World) so `window.trackpollBootstrap` is visible instead of `undefined`.

## 4.33.2
- Fixed FlightAware CAPTCHA loops: switched from stock Playwright to Patchright (removes `Runtime.enable` / `Console.enable` CDP detection leaks), added `--disable-blink-features=AutomationControlled` to the Chrome launch flags, and stopped blocking images, fonts, and consent scripts on worker pages.

## 4.33.1
- New option `disable_flightaware_screenshots` in the add-on Configuration: disables capturing and saving FlightAware page screenshots (and skips the Gemini screenshot fallback) when page data is unavailable.

## 4.33.0
- The tracker's browser is now the real Google Chrome (Debian's Chromium on aarch64), started by the add-on and driven over CDP (`connect_over_cdp`) instead of launched by Playwright. Playwright's launch switches (`--enable-automation` and others) are gone, so `navigator.webdriver` is false and FlightAware sees an ordinary browser. It keeps the same saved profile (cookies, storage, history) in `/data/browser_profile`. If Chrome can't start, it falls back to Playwright's Chromium as before.
- New advanced option `headless_browser`: runs Chrome with `--headless=new` instead of on the virtual display. Off by default; headed stays harder to detect, and the noVNC viewer shows nothing while it's on.

## 4.32.1
- Fixed tabs opened manually in the noVNC browser viewer hanging forever on load: moved the Playwright ad/image route filter from the shared browser context onto only the worker's temporary pages so manual tabs are never paused while the worker thread is idle.

## 4.32.0
- Cloudflare Zero Trust / Access support: added `/api/auth/app-callback` so the Flights iPhone app can complete Cloudflare Access sign-in (Email OTP or Google SSO) in Safari and receive its `CF_Authorization` session token via `ericsflights://auth`.
- Live SSE stream (`/api/events`) now sets `Cache-Control: no-cache, no-transform` so Cloudflare Tunnel does not buffer keep-alive pings.
- Web app API requests now detect expired Cloudflare Access redirects (`opaqueredirect`) and reload cleanly to the Cloudflare login page.

## 4.31.40
- A flight taken off the schedule is removed even after its departure time, unless it left the gate. Before, only flights still in the future were removed, so a cancelled flight dropped from the schedule late (UA1268 EWR-MCO 13 Nov) stayed on My Flights.

## 4.31.39
- Schedule: duty, reserve and standby blocks are no longer read as flights. When a trip's flights cancel, the schedule adds "DUTY EWR 13Nov 14:27 - EWR 13Nov 20:00", which showed as an EWR to EWR flight "Boarding". Titles starting DUTY, SBY, RSV, RES, STBY, RESERVE, TRAINING, SIM, OFF, HOTEL, LAYOVER, RON, REPORT or RELEASE, and any same-airport entry without a flight number, are skipped.
- Ones already added are removed when the add-on starts (it now reads the schedule fresh on start), even if they've started.

## 4.31.38
- Same flight number the day before: FAA messages without a first planned departure (TBFM, surface radar, datalink clearances) are now matched to a leg by the times they carry. Last night's late UA2662 MCO-EWR (TBFM EDCT 23:53, landed 01:35) had been applied to tonight's 19:34 UA2662, showing its EDCT, its landing and "Taxiing to the gate".
- A leg already holding such data has its SWIM facts cleared and read again from the matching messages.
- The FAA EDCT lookup skips EDCTs more than 6 hours past (an earlier day's flight).

## 4.31.37
- Datalink clearance EDCT: ignored when it's one the FAA assigned earlier and has since changed. A DCL that reached us late carried the old EDCT and went over the FAA's newer one (UA2629 MCO-EWR 12 Nov). A clearance EDCT the FAA never had (an airline slot swap) still applies.
- An old clearance EDCT already showing goes back to the FAA's on the next SWIM message for the flight.

## 4.31.36
- TBFM no longer puts a stale EDCT back after an add-on update. 4.31.35 only knew when TBFM's EDCT last changed if it saw the change itself; a repeat of a value held from before the update counted as new (UA2629 12 Nov: 19:15 over the FAA's 19:33). Such a value now counts as old.
- If TBFM's EDCT is showing and the FAA has revised it since TBFM last changed, the next TBFM message puts the FAA's back.

## 4.31.35
- ATC callsign match: no longer picks another flight when yours is late. It only looks for a different callsign when the FAA has nothing under your flight number between your two airports today (EDCT list or any of its messages), instead of judging by the first planned departure time. UA2629 MCO-EWR 12 Nov was filed at 21:10Z, more than an hour off its schedule, so UA776 MCO-EWR (23:15Z) was taken for it and its EDCT (21:45) shown. A wrong match already made is dropped once the FAA's data under your own number shows up.
- TBFM vs FAA EDCT: a TBFM EDCT only replaces the FAA's when TBFM's own value changed after the FAA's arrived. TBFM re-sends the same EDCT every few minutes, and each repeat was overriding the FAA's newer program revision (UA2629: TBFM 00:15Z all afternoon vs the FAA's 21:27Z revision 01:21Z, flipping back and forth).

## 4.31.34
- Turns: when your inbound (or an earlier leg of your airplane's day) is one of your own tracked flights, its data comes from that flight's own checks (if checked in the last 20 min) instead of loading the same FlightAware page a second time.

## 4.31.33
- Landing estimate in the air: the arrival tower's estimate is checked against the FAA radar's and TBFM's. When it's more than 15 min from them and the flight is still over 30 min out, theirs is used (UA2652 SMF-ORD 9 Nov: ORD tower 16:43-16:51 while TBFM 15:30, FAA radar 15:31, FlightAware 15:24 and United 15:33). Close in, the tower's still wins. TBFM's runway estimate is a fallback when neither of the others is fresh. A tower estimate more than 12 h out (another day's flight) is never used.

## 4.31.32
- Airplane's day (rotation): FlightAware links each flight to the one before it, and after an airplane swap a link can still point at the old airplane's flight (UA1892 EWR-AUS kept UA1395 PBI-EWR before it; United had UA1399, 6 Nov). When a leg of your airplane links to a leg flown by another airplane, the rest of the day comes from your airplane's own flight list on FlightAware (its registration page): its flight landing where the later one leaves, before it leaves. One extra page load, reused for 10 min.
- Airplane swaps seen sooner: the datalink clearance of any earlier leg of your airplane's day (not just your inbound's) names the airplane, ~30-60 min before that leg leaves, hours before your own flight.

## 4.31.31
- When ADS-B shows a different airplane on your inbound than the flight's page has, the page is checked once for that airplane (then every 20 min while they still differ), not after every ADS-B check: a page that kept the old tail meant a FlightAware page load about once a minute.

## 4.31.30
- Lighter FlightAware page checks: the browser no longer fetches pictures, video, fonts or the page's ad/analytics scripts (most of the page's work, none of it needed for the flight data), and once the flight data is read the page closes at once instead of running on 2.5 s for a screenshot. A screenshot is still taken when the page has no flight data (for the Gemini fallback), so "Latest Screenshot" only appears then.

## 4.31.29
- A flight you add for a date more than ~2 days out (past AeroAPI's flight data) gets its scheduled times from the airline's published timetable (AeroAPI /schedules, one query, within the monthly budget) instead of showing 12:00–12:00 until the regular lookups can see it. Tried when added and then twice a day until found; shows in the AeroAPI call log as "timetable".

## 4.31.28
- EDCT alerts say where the EDCT came from when it isn't the FAA's program data (the departure tower's system, TBFM, the datalink clearance, the refiled flight plan).

## 4.31.27
- One alert per ground stop / delay program, not one per flight: a program alert with the same title as one in the last 15 min joins it (Alerts list shows it once with "N of your flights: …") and isn't pushed again. Flights checked within the 20 s push batch still go out as one push naming them all.

## 4.31.26
- EDCT from the tower system, the equal case: a flight the tower holds for its EDCT is never planned to take off before the window opens, so the tower's EDCT is at most its estimate + 5 min. When the estimate equals the earliest takeoff and the shown EDCT is later than estimate + 5, the shown one can't be the tower's: estimate + 5 is used (UA2619 PHX this morning: tower 11:29 / earliest 11:29, United 11:34, FAA public 12:10). When estimate + 5 is later than the shown EDCT the airplane can't make its slot and nothing changes (UA1561 DEN at 8 AM: 2:11 PM against a 12:16 EDCT).

## 4.31.25
- EDCT from the departure tower's system (TFDM): when it holds a flight for an EDCT, its takeoff estimate is the start of the EDCT window (EDCT − 5 min) whenever that's later than the earliest the flight could go, and it has the airline's EDCT, slot swaps included, which the public FAA data doesn't. Checked against United's own EDCTs: UA2619 PHX 11:59 then 11:34 (FAA public 12:10), UA1561 DEN 12:01 (FAA public 12:45), UA442, UA1117 and UA597 equal. Used only when the estimate is clearly later than the earliest possible takeoff (equal means it's just the queue), not inside a ground stop holding the flight, and when it differs from what's shown by 2 min or more. "EDCT from" says "the departure tower's system".
- The Times card's EDCT row names where the EDCT came from (TBFM, Tower, Datalink, Flight plan, FAA) instead of always "FAA".

## 4.31.24
- FlightAware page checks follow the settings again. An update from FAA SWIM (no page load) set the next page check 20 s out, so the FAA's steady news for a flight (TBFM, the tower, programs re-sent every 15 min) meant a page load every couple of minutes. SWIM updates now leave the schedule alone; only a takeoff, landing or diversion still brings the next page check forward.

## 4.31.23
- A flight in a delay program under another radio callsign is found from the FAA's EDCT list itself: same airline, same airports, same first planned departure (within 15 min), and only when exactly one matches. UA1835 SFO-DEN flew as UAL8235 (it's in the DEN program's flight list under that), so its EDCT and everything else the FAA sends now reach it even when FlightAware/AeroAPI don't report the ATC callsign.

## 4.31.22
- FAA SWIM follows a flight's ATC callsign too, when FlightAware or AeroAPI report one different from its flight number. UA1835 SFO-DEN on 22 Oct had no FAA data at all under UAL1835 (only its late SAN-SFO leg and the next day's flight), so no EDCT, clearance or surface data reached it. The Lookup Log says when a flight is followed under another callsign.

## 4.31.21
- SWIM samples: each flight's FAA EDCT now keeps its history (every earlier value and when it came), and the samples list the EDCTs of every flight with saved events, not only those watched right now (an inbound that has taken off drops out of the watch list).
- SWIM samples: up to 120 events per flight (was 40): TBFM's amendments around takeoff were pushing out everything before them.

## 4.31.20
- Fixed "The network connection was lost" in the iPhone app after Ask AeroAPI (and Refresh): the add-on answered without reading the request's body, so the connection ended in a reset even though the action had gone through. Every POST's body is now read first.

## 4.31.19
- "Ask AeroAPI now": a repeat of the same check within a minute (the iPhone app retries once when its connection drops) gets the first answer instead of a second paid query.

## 4.31.18
- Alerts: a ground stop outranks the delay program at the same airport. While a stop holds your flight (or may), the program's alert waits; once the stop is over (and 5 min have passed, since the FAA extends a stop by cancelling and re-issuing it), the program alerts if it still applies. No more two alerts for one airport when you add a flight.
- Adding a flight picked from a lookup: its page fills in at once from that AeroAPI answer (times, gates, airplane) instead of showing a placeholder until the tracker's first full check, which now runs next.

## 4.31.17
- EDCT ground-stop check: only when the stop is known to include your departure (its scope names your airport or center). A stop whose scope can't be read no longer sets a TBFM EDCT aside.

## 4.31.16
- EDCT ground-stop check: also uses the NAS status page's ground stops, so it works right after a restart (the SWIM list is empty until the FAA re-sends the stop, ~15 min).

## 4.31.15
- EDCT: a flight already showing a TBFM EDCT that falls inside a ground stop holding it goes back to the FAA's own EDCT on TBFM's next message (4.31.12 only stopped new ones; UA2763 kept the stale 19:40 it had taken before). The Lookup Log notes it.

## 4.31.14
- Ground stops and delay programs: the reason now comes from the ATCSCC advisory's "IMPACTING CONDITION" in words ("RWY-TAXI / CONSTRUCTION" → "Runway/taxiway construction", "WEATHER / THUNDERSTORMS" → "Thunderstorms") instead of the flow message's bare code ("RWY"). It shows on the program card, in its alerts and in the EDCT banner; until the advisory arrives the code is used as before.

## 4.31.13
- Flight banner: when a ground stop is holding your departure, the EDCT line says "held by a ground stop" (not the delay program behind it) and the banner is red like the ground stop card. FAA reason codes read as words (Rwy → runway, Wx → weather, Vol → volume).

## 4.31.12
- EDCT: a TBFM (metering) EDCT earlier than the end of a ground stop that holds your departure is no longer used. UA2763 EWR-BOS on 21 Oct: the FAA moved it to 20:01 when the BOS ground stop (until 20:00) began, but TBFM's first message for it at 19:37 still carried the old delay-program slot 19:40, and the add-on switched to that. The FAA's EDCT is kept and the Lookup Log says why TBFM's was set aside.

## 4.31.11
- Datalink clearances: route changes are now read. A "MODIFIED RTE" or "REVISED RTE" clearance (e.g. UA2309 DEN rerouted SMMUR2.DAAYE…J2 before departure) gives the new route, departure procedure, departure frequency and destination, and the Lookup Log says "revised route …". Before, these came through with only the tail and altitude.
- SWIM samples: a delay program's advisory that TFMS re-sends every 15 min unchanged is counted on the entry already kept (repeats, last) instead of filling the 20 slots, so the trail keeps the program's actual changes.
- SWIM samples: a delay program's flight list (FADT) larger than 250 KB is saved as its head plus the part around your flight, so your flight's own EDCT record isn't cut off (UA597's was).

## 4.31.10
- Google Drive backup: History flights' Lookup Logs are now in the backup zip (logs/) along with history.json and the tracks, and Restore brings them back. Adding a log to a flight already in History triggers a backup.

## 4.31.9
- Passport: a finished flight keeps its Lookup Log. It's saved with the flight when it goes into History (data/logs/<id>.json, merged on each re-save) and shown on its History page in the web app and the iPhone app. Flights already in History get theirs on the next check while their leg is still on the board; older ones never had one saved. Deleting a flight or clearing History removes its log too.

## 4.31.8
- SWIM samples: every ground delay program / ground stop message (revisions, cancels, purges) for the airports your flights depart, land at or hold an EDCT for is now kept (last 20 per airport, 36 h, survives restarts) and saved in the samples zip under your_flights/programs/. This is to see what a program did at the minute an EDCT was removed (UA442 was released by the SAN GDP mid-taxi). Data only; no EDCT rules changed.

## 4.31.7
- SWIM samples: EDCT trail files are numbered, so two records in the same second no longer collide (the zip asked to overwrite on unzip).

## 4.31.6
- EDCT evidence survives restarts: every TBFM record that carries an EDCT for one of your flights is saved on the EDCT trail (kept on disk, in the SWIM samples under your_flights/edct_trail), and the parsed SWIM events for your flights are saved too, so a restart no longer wipes what showed where an EDCT change came from. Before, the TBFM message with the EDCT was pushed out of the samples by the many updates that follow it within minutes.

## 4.31.5
- The lookup log names where an EDCT change came from: TBFM (metering), the refiled flight plan, the datalink clearance, or the FAA. Confirmed live: TBFM's per-flight record carries the current EDCT (`etm`, with `est` EDC), slot swaps included. UA1100 LAX-SAN moved from the FAA's first slot 8:30 PM to United's 9:15 PM as soon as TBFM created the flight's record, about an hour before takeoff.

## 4.31.4
- Took out 4.31.3's "slot has probably moved" flag until there's more data on how slot changes show up. Everything else stays (the refiled flight plan rule, TBFM).

## 4.31.2
- Metering (TBFM) line uses the fields as the live feed sends them: release time = `std` (TBFM's scheduled departure, when departures are metered), EDCT = `etm`, scheduled (metered) landing = `sta_rwy` (else its estimate `eta_rwy`), the meter fix with its scheduled or estimated time, and the departure runway. `ctm` turned out to be a coordination-fix time, not a release time, and isn't shown. (UA1577 into SAN: metered landing 8:48 PM via LEJEN.)

## 4.31.1
- TBFM reader matched to the real feed (tbfmmeteringpublication 1.1: `<tma>` messages with an `<air aid dap apt airType>` record per flight and its fields in groups like `<flt>` and `<eta>`): every field under a flight's record is read now, not only the top level, so meter-fix times and the rest come through.
- SWIM samples keep one example of each TBFM record layout, so scheduled times, release times and EDCT records can be checked as they appear.
- Flight Details → Metering shows the meter fix time (scheduled when metered, else estimated) and the scheduled runway time.

## 4.31.0
- New optional FAA SWIM feed: TBFM (Time Based Flow Management, the metering system). Set the TBFM subscription's queue, VPN (TBFM) and its own password in the add-on options (TBFM section; the username and URL default to the TFMS one and ems2). For your flights it reads TBFM's departure release time, the EDCT TBFM holds (which follows airline slot swaps the public flight-data feed doesn't carry), the meter fix, runway and scheduled runway times. Shown under Flight Details as Metering (TBFM), and the EDCT row says where the EDCT came from (TBFM, the refiled flight plan, the datalink clearance, or the FAA's assignment).
- TBFM messages for your flights are kept in Settings → SWIM samples, so the reader can be tuned to what the feed actually sends.

## 4.30.5
- One color scheme everywhere, the same as the iPhone app: green early or on time (under 5 min late), amber 5-29 min late, orange 30+, and red only for cancelled or diverted flights. The status banner follows it too (a late flight's banner is amber or orange, not red).
- Your inbound's dashed line on the map starts at the airplane once it's moving (only what's left to fly), instead of drawing the whole route behind it.

## 4.30.4
- EDCT slot swaps: when a flight holds an EDCT and a later FAA flight message shows its flight plan refiled to another departure time, that time becomes the EDCT ("from the flight plan"). Airlines swap slots within a program and refile to the new EDCT, and the swap itself isn't in the public feed (UA1577 SFO-SAN: the FAA's first slot 8:27 PM, United's swaps to 7:59 then 7:42; only the refiled 7:42 reached the add-on).
- A datalink clearance's EDCT now wins when it's newer than the one held, even over the FAA's first assignment.
- 4.30.3's rule is narrowed: only the tower system's target takeoff can retire an EDCT, not its earliest-possible time (a flight with a 7:42 slot can be ready at 7:07).

## 4.30.3
- A stale EDCT is dropped when the tower's own system (TFDM) plans the takeoff well before it (15+ min), after the EDCT came in: the flight was released from the program (a revision, a slot swap, an exemption) and the new time never reached this feed, often because it was sent while the add-on was restarting (the FAA feed has no replay). TFDM builds EDCTs into its plan, so it doesn't plan an early takeoff for a flight still holding a slot. The lookup log says when this happens. (UA1577 SFO-SAN kept the morning's 8:27 PM slot while the tower planned 7:07 and it left at 7:10.)

## 4.30.2
- The flight list now carries each flight's EDCT, so the iPhone app's flight page opens with it in the banner instead of switching to it a moment later.

## 4.30.1
- An EDCT now shows at the top of the flight, in the status banner, in amber: whether the gate time is still on time, the takeoff slot and how late it is, and which ground delay program or ground stop is holding departures (and why, e.g. volume). It no longer sits as a small line under the departure time.
- Airplanes on the map have a crisp black outline like Flighty's, and white ones are shaded to silver, so they stand out on concrete and runways.

## 4.30.0
- The map is now Leaflet everywhere: the app at the normal address is what you've been testing at /leaflet/ (flat satellite map, routes and dots drawn live, the softer layer under loading tiles, the calm start). MapLibre is gone, along with the 3D globe and the Map shape setting, and the add-on no longer downloads it when it builds.
- /leaflet/ still opens the same app, so a "Flighty L" Home Screen icon keeps working; you can delete it and use the normal one. Notifications, saved tiles and settings carry over.

## 4.29.1
- /leaflet/: a calmer start. Opening the app used to show a blank dark map, then the routes on their own, then the satellite popping in, then the sheet nudging into place. Now the map and the sheet stay hidden for that moment and fade in together once your routes are framed and the first imagery has loaded (never more than 1.5 s; pages without a map show at once).

## 4.29.0
- /leaflet/: routes, your track, the filed route, fixes and airport dots are now drawn live, like the MapLibre map: redrawn in the same frame as every drag, pinch and camera move, at their real size the whole time. No more stretching mid-zoom, giant dots, fading out during long zooms, or catching up a moment after the map stops. (Borders, center boundaries and airport diagrams still draw the old way.)

## 4.28.8
- /leaflet/: routes stop flashing out and back in. Every live update (a few seconds apart while you're flying) took every route, track and airport dot off the map and redrew it, even when nothing had changed; now only what actually changed is redrawn.
- /leaflet/: routes only fade out during the long zooms (an airport button, coast down to the gates), not when a page simply reframes them.

## 4.28.7
- /leaflet/: opening the app no longer starts over Canada and swoops down. The first framing ran before your flights had loaded, so it settled on a default view and then flew to your routes a moment later. Now the map waits for the flights and frames them in one go, and it opens on the last My Flights framing, so usually nothing moves at all.

## 4.28.6
- /leaflet/: ground delay programs and ground stops shade their centers again. Each center's low and high altitude boundaries are one shape, and Leaflet filled it "even-odd", so wherever the two overlap (almost everywhere) the shading cancelled out and only the outlines showed. They're now filled as one combined area, like the main app.

## 4.28.5
- /leaflet/: routes no longer jump around during a camera move. Redrawing them mid-move (4.28.2) landed a frame behind the camera. Now, once an airport/route camera move has zoomed more than a level, the routes and dots fade out for the rest of the move and come back drawn sharp where it stops, so there's no stretched giant dot either. Pinches and drags never hide them.
- /leaflet/: faster camera moves: about a second at most, even zooming from the whole coast down to an airport (was up to 2 s).

## 4.28.4
- /leaflet/: fixes 4.28.3 turning the map white and Safari closing the page ("A problem repeatedly occurred") when zooming out. That version held far too much for iPhone Safari's memory: a whole-earth layer stretched up to 128 times its size, a wide ring of extra tiles at every zoom, and the satellite dimmed by fading the whole tile layer, which makes Safari draw every layer into one huge picture while zooming. All three are gone: the softer layer under the sharp one is now a single zoom softer with a quarter of the tiles, the ring around the screen is back to normal, and the satellite is dimmed per tile.
- /leaflet/: the automatic switch to a new version happens at most once a minute, so a page that can't load can never keep reloading itself.

## 4.28.3
- /leaflet/: no more black screen when zooming out from an airport. The whole earth at zoom 3 (saved on the phone the first day) now sits under everything up to a regional view, and the softer imagery layer refreshes every 3 zoom levels during a long camera move, so the map fills in as it pulls back instead of shrinking to a small square.
- /leaflet/: sharp tiles no longer try to load on every frame of an airport/route camera move. Each new level cancelled the one before, so nothing finished; now they load where the camera stops (dragging still loads as you go).
- /leaflet/: the app switches to a new version by itself. The page opens from the phone's copy for speed, so after an update the first launch still ran the old code; now it reloads into the new one right away if you just opened it, or the next time you leave the app.

## 4.28.2
- /leaflet/: no more black squares while dragging. Under the sharp satellite imagery there's now a second copy two zooms coarser (a sixteenth of the tiles, nearly always already on the phone), so anywhere a sharp tile is still loading you see the earth, just softer, until it arrives.
- /leaflet/: tiles load while you drag and zoom, not only once you let go, and a wider ring of them stays in memory around the screen, so panning back is instant.
- /leaflet/: zooming sharpens on the way in instead of staying blurry until the camera stops.
- /leaflet/: the airport dots (and route lines) keep their size during long zooms. They were drawn once and stretched with the map, so tapping an airport blew its dot up past the whole screen.

## 4.28.1
- /leaflet/: the satellite map no longer looks scrambled. Every tile was drawn 256 px wide, but Full sharpness lays 128 px tiles (and Fast 512 px), so each square showed the wrong piece of the world under the borders and place names. Tiles are now drawn at their real size, still overlapping by half a pixel so no seams show.

## 4.28.0
- New setting (Settings → Notifications): **Open alerts in the iPhone app**. When on, tapping a Home Assistant notification opens that flight in the Flights iPhone app (link `ericsflights://leg/<id>`, a scheme of its own, so it never opens Flighty or anything else). Off by default: taps keep opening this web app.

## 4.27.0
- Test: the whole app again at **/leaflet/** (e.g. https://ericsflights.duckdns.org:8090/leaflet/), drawing its map with Leaflet instead of MapLibre, to compare side by side. Same add-on, same data and alerts; nothing about the normal app changes. Add it to the Home Screen as its own icon ("Flighty L").
  - A flat map (no globe). The satellite tiles are plain pictures the browser moves and scales itself: while the camera moves, the ones already there are stretched, and sharp ones load where it stops.
  - Everything else carried over: routes, filed route and fixes, the flown track, airplanes (yours, the inbound, everyone else's), place names and borders, the night side, NOAA/RainViewer radar, airport diagrams with runway/taxiway/gate labels, surface traffic, FAA program maps, Passport, the trip-map download and saved tiles (kept by the service worker now).
  - Map sharpness there: Full = sharp on a Retina screen (four times the tiles), Balanced = standard, Fast = a quarter of the tiles. No Map shape setting (it's always flat).

## 4.26.0
- Smoother long zooms (the airport buttons, the locate button, zooming out to your routes): while the camera moves the map keeps showing the imagery it already has, stretched, and refreshes it only every 3 zoom levels, instead of loading and drawing every zoom level it passes for a split second. The sharp imagery loads where it stops (usually already on the phone). Touching the map ends it at once.
- Airport diagrams are ready before you zoom in: both of the flight's airports are put on the map as soon as its page opens (drawn from zoom 12.5), instead of being fetched and built after the camera stops.
- Airport diagrams open from the phone's copy right away (refreshed in the background), instead of waiting on the add-on first.

## 4.25.1
- FAA registry: no more monthly download. After the first one, a fresh copy is downloaded only when a tail isn't in it or is listed as a different type than the flight (at most once a day).

## 4.25.0
- Aircraft card: "First flight · Oct 23, 2012 · 13 years 11 months old" under the picture, on every flight and inbound page, for US-registered tails. From the FAA aircraft registry: its airworthiness date (within days of an airliner's first flight). An airframe that came from abroad with no earlier US record shows the year it was built instead.
- The add-on downloads the FAA registry (registry.faa.gov ReleasableAircraft.zip, about 70 MB) a minute after first start and loads it into /data/faa.sqlite (about 25 MB; the zip is deleted after). It downloads a fresh copy when a tail isn't in it yet (newly registered) or is listed as a different type than the flight (a reused N-number), at most once a day, and every 30 days anyway. Earlier registrations of the same serial number are checked for the airframe's first airworthiness date.
- If the FAA site won't answer the add-on, put ReleasableAircraft.zip in /share and it's used instead.
- Setup check: an FAA registry line (aircraft loaded, file date, errors).

## 4.24.2
- Map for your trips resumes by itself when the app comes back on screen (after swiping home, locking the phone or switching apps), skipping what's already saved, instead of waiting for the next fresh start.

## 4.24.1
- Map for your trips downloads much faster on your home network: 8 tiles at a time with no pauses (the add-on tells the phone when it's on a home address; Tailscale counts as away). Away it stays at 2 at a time, gently, so the map you're looking at comes first.
- Map sharpness Balanced and Fast now also load half as many map tiles (256 px instead of 181), so the map fills in faster; Full is unchanged. Switching re-loads the map.

## 4.24.0
- United 737 pictures in today's livery from Kyle's AI Works (kyles-ai-works.com): 737-700, -800, -900/-900ER, MAX 8 and MAX 9. The add-on downloads them on first start into /data/livery, cuts them out, and checks each one's paint: only the current livery (blue engines, no gold) is used, older-livery pictures are skipped. Not stored in the repository.
- The flight page and inbound page show the picture of the exact tail when there is one, else one of the same type. The 737-700 now has its own picture, and the -900 no longer shows the old gold-globe livery.
- Passport: the Most flown aircraft card shows the real picture for that type.
- The pictures are kept on the phone (offline) and downloaded with the trip maps.

## 4.23.1
- Map for your trips now also saves: each trip airport's diagram (runways, taxiways, gates, names) so it draws with no signal; every zoom over those airports from the region (zoom 9) down to the gates (zoom 16), wider at close zooms; and the airports and routes of the aircraft's inbound legs.

## 4.23.0
- Settings: rows with a choice (Map sharpness, Map shape, Map, Radar source) now put the label on top and the choice full width underneath, so nothing is cut off on the phone.
- Map: Mapbox and Google are gone as choices; Satellite (Esri) or Dark. Anyone who had them picked is moved to Satellite.
- New: Map for your trips. While the app is open, it quietly downloads the satellite imagery along your upcoming flights' routes (next 14 days), close-ups of their airports down to the diagram view, and the airports in your Passport, and keeps them on the phone with the tiles you've seen, so those maps open complete with no signal. Skips what's already saved, runs at most every 6 hours, pauses with Data saver on. Settings → Map for your trips → Update runs it now.
- The phone now keeps up to 16,000 map tiles (was 6,000).

## 4.22.1
- Settings → Map sharpness: Full (as before), Balanced (half the pixels) or Fast (a quarter). The map is the same size on screen but softer, and has far less to redraw each frame, for smoother dragging and zooming. Takes effect at once.

## 4.22.0
- Notifications straight to your phone (Web Push): Settings → Notifications on this phone → Turn on. Alerts arrive as Flighty, from the Home Screen app itself, and tapping one opens the app right on that flight (or switches to it if the app is open). Uses the app's https address and iOS 16.4 or later; open the app from the Home Screen icon to turn it on. "Send a test" checks it.
- Settings → Home Assistant app notifications: turn it off once your phone gets alerts directly, so each comes once. On by default.
- Everything offline: besides the app itself and the map tiles, every piece of data the app reads (flights, inbound legs, Passport, airports, alerts, place names, airport diagrams, settings) is kept on the phone and used when the add-on can't be reached; the Live dot turns gray while you're on the saved copy. The app also asks iOS to keep its storage rather than clear it when space runs low.
- App manifest filled out (id, scope, portrait, maskable icon).
- The add-on now includes the cryptography package (for signing and encrypting notifications).

## 4.21.0
- The Aircraft card shows the real airplane for United's 737s: cut-out side views of the 737-800 (also used for the -700 for now), 737 MAX 8, 737-900 and 737 MAX 9 (also the MAX 10). Other types keep the drawing.
- How many times you've flown that tail: "You've flown N38459 3 times before" or "First time on N38459", on your flight and on each inbound leg's page.
- Inbound legs show the aircraft's name (Boeing 737-900) instead of just the type code.

## 4.20.2
- An inbound leg's page has a Lookup Log, laid out exactly like your flight's: dated entries, source pills, the lines each source reported and the changes (or "No changes"). It replaces the inbound's Data Log. Each FAA, tower, surface-radar or airline message is an "FAA SWIM" entry, and your inbound's page also lists its own lookups (its FlightAware page, its transponder).
- Your flight's page is back to just the Lookup Log (no separate Data Log), with every FAA SWIM line now kept. The dedupe that dropped "landing est. 19:49" after "19:48" no longer applies to SWIM lines.

## 4.20.1
- Your flight's page now has the same Data Log as an inbound leg's: what the FAA, the towers, surface radar and the airline said, line by line, as it comes in. Before, these lines went into the Lookup Log, whose transponder dedupe turned digits into "#", so "landing est. 19:48" and then "19:49" read as the same line and every update after the first was dropped.
- Your inbound's page now has a Lookup Log too: its FlightAware page and transponder checks, and what they changed (Inbound, Inbound due, Tail). Both pages show Data Log then Lookup Log.

## 4.20.0
- An inbound leg's page is now the same page as your flight: the status banner, departure and arrival with times, gates and terminals, the progress line, Good to Know (weather, FAA programs at its airports, time zone change), its own Inbound Aircraft card (the leg before it, with the turn), the Times card with who reported each time, the Aircraft card, Flight Details, METARs and the map. Plus the strip of the airplane's day at the top and the FAA Data Log at the bottom. Tapping a leg in its Inbound Aircraft card goes one further back.

## 4.19.0
- Inbound legs use the FAA's data exactly like your own flight: your inbound, its inbound and so on read the same SWIM feeds (TFMS, TFDM towers, STDDS surface radar, the airline's own messages) with the same priority over FlightAware. So an inbound shows "In the air" the moment the FAA reports its takeoff, with the FAA's landing estimate and taxi-in, instead of waiting for FlightAware (it could sit at "Taxiing" well after takeoff). Turn times and lateness use those times too. A SWIM message about any inbound leg refreshes your flight within seconds, as one about your own flight does.
- Data Log on each inbound leg's page: what the FAA, towers, surface radar and the airline said and when. The four times on the page say who reported each one (FAA, IAD tower, United, FlightAware…).
- Each inbound leg's SWIM data and log are kept until 15 minutes after it's at the gate, then dropped.
- No EDCT push notifications for inbound legs (only your own flights).

## 4.18.4
- Inbound arriving after you're due out: the turn bar now reads "lands 56m after you're due out" (full red bar) instead of "56m turn", and the warning says "Inbound lands 56 min after your departure" instead of "Short turn: -56 min".
- An inbound that has pushed back but not taken off shows as Taxiing, with how long ("Taxiing · 34m"), when it pushed back, and that it hasn't taken off yet, instead of "Departing". The inbound timeline says "Taxiing since 7:12 PM · arrives 9:14 PM" instead of its old departure time.

## 4.18.3
- Smoother first zoom into an airport: a moment after a flight's map opens, while nothing is moving, the app prepares each of its airports (and its inbound legs' airports) in small slices. It builds the airport diagram, draws all the runway/taxiway/gate labels into the map, and saves the close-up satellite imagery (zoom 12–15) on the phone. Before, all of that happened in the middle of your first pinch, which caused the stutter.

## 4.18.2
- Fixed: no surface traffic on inbound legs' pages. The add-on only collected FAA surface radar for your own flights' airports. It now also collects it for your inbound legs' airports (until each lands), and follows their callsigns in the SWIM feeds.

## 4.18.1
- EDCTs for inbound legs: the FAA's TFMS feed carries every controlled flight, so your inbound (and its inbounds) now show their EDCT too. They're matched by callsign, departure airport and that day's departure time. It shows on the Inbound Aircraft card (an amber "EDCT 4:12 PM" pill and a line saying when), in the inbound timeline, and as a chip on each inbound leg's page. It disappears once that leg takes off. Needs the SWIM TFMS subscription.

## 4.18.0
- Surface traffic on inbound legs: an inbound leg's page (and every earlier inbound) shows live ground traffic at that leg's airports. It shows the departure airport while that airplane is still there and the arrival once it lands, with that flight highlighted, plus whichever of the two you zoom in on. On your own flight's page, zooming in on an inbound leg's airport shows its traffic too. Needs STDDS, and covers airports with FAA surface radar.

## 4.17.5
- Zooming far out (center button from an airport) now pulls back like a camera: the zoom eases out while the center moves only as fast as the view widens, so the airport stays put at first and the view settles over your routes as it opens up. (4.17.3's fly-to slid sideways first, then zoomed out.) Zooming in to an airport still flies, which already looked right. Touching the map stops it.

## 4.17.4
- No black screen when zooming all the way out from an airport: the soft backdrop under the map now always uses the whole world's coarsest imagery (zoom 0-3, 85 tiles, about 2 MB), downloaded once and kept on the phone. Mid-flight from an airport out to your routes there's always earth underneath, sharpening as tiles arrive, instead of black where nothing was loaded yet.

## 4.17.3
- Zooming out from an airport with the center button (or any big jump in zoom) now flies: the camera rises in an arc and settles over your routes, instead of sliding sideways while zooming out, which on the globe looked like passing through the earth. Short moves still glide as before.

## 4.17.2
- The page declares itself dark from its very first byte (color scheme and background on the page itself), so the web view starts dark instead of flashing its default gray for a frame between the launch image and the app.

## 4.17.1
- No gray flash when the Home Screen app opens: iOS shows a launch image while the app starts. It showed gray because there wasn't one; now it's black, for every current iPhone size. The app's manifest colors are black too. iOS reads these when the app is added to the Home Screen, so remove the Flighty icon and add it again from Safari once.

## 4.17.0
- Map shape: Settings → Map shape → Globe or Flat. Flat is lighter to draw, so dragging and zooming are smoother. Framing, names, borders, radar and every page work on both; the globe-only adjustments switch off on the flat map. Globe stays the default.

## 4.16.1
- Removed the saved map picture shown while the app starts: it looked blurry, and swipes moved the live map hidden underneath it.
- No white flash when the app opens: the page is black from the first moment.

## 4.16.0
- The app opens instantly: on the add-on's https address (the Home Screen app), the page and its files are kept on the phone by a small service worker and open with no wait for the add-on (before, each launch waited for a round trip over Tailscale: about a second of black). A fresh copy is fetched in the background each time, so an add-on update shows up on the next launch after it. Through Home Assistant the page's address changes every session, so this applies only to the direct address.
- The saved map picture now works on iPhone (it was reading the map after Safari had already cleared it, so nothing was saved), and it shows from the first moment.
- No signal, or the add-on unreachable: the app opens and shows your flights from the phone's copy with the Live dot gray, instead of "Can't reach the add-on".

## 4.15.5
- No black map when the app opens: the last My Flights map is kept as a picture on the phone and shown instantly, then fades into the live map once its tiles are drawn (usually under a second). It's refreshed whenever the map settles on My Flights, and only used at the same screen size.
- First Passport visit after opening: the list now moves to Passport's resting spot as soon as the page appears (from the phone's copy), instead of after the fresh data arrives from the add-on. The map frames once, for the right room, instead of moving a moment later. That delay is why it only happened the first time.

## 4.15.4
- My Flights frames your routes in the open part of the map: clear of the blurred strip under the status bar (with the credit line) and of the button column on the right, so they're no longer tucked under either. A flight's page also stays clear of the top strip. Passport is unchanged.

## 4.15.3
- Routes framed by eye: after the first estimate, the map measures where your routes' northern, southern, eastern and western ends actually land on screen and adjusts until they're the same distance from the edges of the map above the list. That takes out the globe's curve, which left them sitting high. Long routes count their arc (EWR–SAN bows north), not just their airports.
- The framing uses the whole map above the list (less of a band under the status bar and above the list).
- Pull the list down (or back up) and the picture slides so your routes stay centered in the map you can see.
- Passport: one smooth movement when you open it (it waits for the list to stop moving, then frames once), instead of a move and then a correction.
- Place names and state lines no longer disappear when you drag north. The globe lowers its zoom number toward the poles, and the names' zoom rules now account for it.

## 4.15.2
- Passport opens framed right the first time: the map waits for the sheet to settle at Passport's resting spot (lower than My Flights) and frames for the room actually left, the same as the center button does.
- My Flights leaves room around your routes, like Flighty (they fill about 80% of the space above the sheet instead of running edge to edge). A flight's page keeps a little room too; FAA program maps still use all of it.
- Passport's routes are centered left-to-right, the same way as My Flights'.

## 4.15.1
- The globe is framed face-on, like Flighty: the camera looks straight at the middle of your routes and the picture slides up above the sheet, zooming out as far as needed (a whole globe for Passport). Before, it aimed the camera far south of the routes to make room for the sheet, which tilted the view: routes looked squashed near the top edge of the earth (worst on Passport, after deleting a flight, and on a flight with its inbound leg), and closing a flight came back a little low.
- Returning to My Flights frames it the same way every time.

## 4.15.0
- Esri map: plain satellite imagery ("Imagery", not "Imagery Hybrid"), with place names and borders drawn by the app instead of Esri's label pictures. Names are crisp text at every zoom and keep their size between zooms (no more blurry or jumping labels): countries in spaced capitals, states and provinces smaller, cities with a dot, larger ones first, each appearing at the zoom Natural Earth suggests. Country and state borders are thin lines. Your airports and flight labels always take priority, and names that would collide are left out.
- The data comes from Natural Earth (public domain). The add-on downloads it once (about 10 MB, from GitHub), keeps a small file for 180 days, and the phone keeps its copy for a week.
- Mapbox, Google and Dark keep their own built-in names.

## 4.14.1
- Map credits in one place: a single line at the top left, level with the map buttons, always spelled out instead of a collapsible "i". Mapbox's wordmark and Google's imagery credit now sit in that line too, instead of a second line below it.
- No more "zooming" when you drag north or south: the globe lowers its zoom number as you move toward the poles, which switched to coarser tiles (soft imagery, baked-in labels jumping bigger, most visible on Mapbox and Google). The map now keeps the same tiles as long as the globe looks the same size.

## 4.14.0
- HTTPS on the direct port: turn on "HTTPS on the direct port" in the add-on Configuration and the add-on's own web port serves https with your certificate from /ssl (fullchain.pem + privkey.pem by default, the Duck DNS add-on's names). Open it by the certificate's name, e.g. https://yourname.duckdns.org:<port>/. On https the map-tile cache works there too.
- The same port still answers plain http, so the Home Assistant app (which reaches the add-on that way) is unaffected.
- Renewed certificates are picked up automatically, no restart.

## 4.13.0
- Mapbox satellite (optional): add a Mapbox access token in the add-on Configuration and Mapbox joins the map styles (Esri → Mapbox → Google → Dark, whichever you've set up). Its satellite-streets tiles are Retina-sharp with roads and place names built in, and Mapbox's credits stay on screen while they're showing. Free up to 200,000 tiles a month. Like Google's, they aren't kept on the phone.
- Fixed: Google's logo and credit could stay on screen after switching away from Google.

## 4.12.0
- Map tiles you've seen stay on the phone: Esri satellite, labels and the dark map are kept, so places you've already looked at open instantly, even with no signal. In testing, a reload made 0 tile downloads. Up to 6,000 tiles are kept, oldest dropped first. Settings shows the count and has a Clear button. This needs the https address (the Home Assistant app); on a plain http address tiles load as before.
- Sharper satellite map, including when you drag north or south. The map rounds to the nearest tile zoom, and the globe zooms out slightly as you drag toward the poles, so tiles could be blown up to almost 3x on a Retina screen. Now the worst case is 2x, for about twice the tiles (the 4x version in 4.11.2 stuttered).
- Google satellite (optional): add a Google Maps API key in the add-on Configuration (Map Tiles API enabled) and the map-style button cycles Esri → Google → Dark. Google's tiles are Retina-sharp with roads and place names built in, and show Google's logo and imagery credit as Google requires. They aren't kept on the phone (Google's terms). Google's free allowance is 100,000 tiles a month, then $0.60 per 1,000. If the key doesn't work, the map stays on Esri and Settings shows Google's error.

## 4.11.3
- Smooth dragging again: back to normal-size satellite tiles. The sharper tiles in 4.11.2 meant 4x as many tiles, which made the zoomed-out globe stutter and showed black squares while they loaded.
- No more black squares while dragging: a coarse copy of the map (a handful of cached tiles) sits underneath, so a spot that hasn't loaded yet shows a softer earth until the sharp tiles arrive.

## 4.11.2
- My Flights map opens with your routes centered on the screen and as large as the width allows. Before, it was pushed left to dodge the buttons, which made the globe look lopsided.
- Sharper satellite imagery when zoomed out. Tiles now draw at the screen's full resolution instead of blown up 2x. That means more, smaller downloads, so Data saver keeps the old, lighter tiles.

## 4.11.1
- Program map opens framed on the centers it covers (usually the whole US), using the full width of the screen. Before, the West Coast centers' ocean areas zoomed it out to the whole globe.
- Map labels are just airport codes now (SAN, SFO), without "delay program" or "you · held".

## 4.11.0
- Ground stop / GDP cards are one line now: the airport, the program, until when, and whether it includes your flight. Tap to open the scope, the map and the FAA advisory. They remember whether you left them open.
- The airport-status (tower) button on the map turns amber for a delay program that includes one of your flights or its inbound, red for a ground stop or closure that does. Otherwise it stays white.
- EDCT moved to the departure. On the flight page it sits under the departure time, and in Times it's right under Takeoff.
- Dropped the "Delayed 40 min" banner, since the times already show it. The Home Assistant problem sensor still reports it.
- Fixed: on the inbound timeline, the This Flight arrow sat off the line, crowding the first airport.

## 4.10.0
- Notification link now takes a full address. Put the add-on's own web address there (e.g. `http://homeassistant.local:8099/`, with the 8099 port set under Network) and tapping a push opens Safari right on the flight it's about. A link to another app (e.g. `shortcuts://run-shortcut?name=Flighty`) is sent unchanged, so iOS opens that app. Blank still opens the Flights panel in the Home Assistant app. A pasted Home Assistant page address (one with a path) still opens that panel in the app, as before.
- iOS can't open a Home Screen web app from a notification. A web link always opens in Safari.

## 4.9.0
- Every page opens instantly: as soon as the app opens (and when you come back to it, at most every 5 minutes) it fetches every page's data in the background, one request at a time behind what you're looking at: your next flights first, then Passport, Airports, Alerts, the rest of your upcoming flights, Settings and Notifications. Each is kept on the phone, so it opens at once (in testing, 2–50 ms) and still opens with no signal; it then refreshes in place if anything changed. Data saver fetches only the next 3 flights.
- Alerts, Notifications and Settings draw from the phone's copy first too.
- The Live dot turns gray as soon as a request can't reach the add-on, instead of after 35 seconds of silence.

## 4.8.0
- Add a Flight: type the flight number (the date is today unless you change it) and tap Find flights. With an AeroAPI key and a date from 9 days back to 2 days ahead, one AeroAPI query lists every flight with that number that day (route, times, aircraft, tail); tap yours. The flight you pick reuses that answer as its first lookup, so adding it doesn't spend a second query. Later dates (or no key) ask for the airports and add right away, no waiting.
- "Not listed? Enter the airports" for anything the lookup doesn't show.
- Fixed: the map's credit line showed on pages without a map.

## 4.7.1
- Fixed: the Add a Flight page (and a Settings row) were wider than the screen, so iOS zoomed the page out. The hidden buttons behind the Mine / A friend's switch stretched across the page.

## 4.7.0
- Radar from NOAA: the National Weather Service's MRMS mosaic (every NEXRAD radar merged and quality-controlled: ground clutter, birds and false echoes removed), the same as radar.weather.gov. Covers the US, Canada, the Caribbean, Alaska and Hawaii, refreshed every 5 minutes, sharper zoomed in. RainViewer (worldwide but unfiltered) is still a choice in Settings → Radar source.

## 4.6.0
- Past flights' Times card says where each final time came from (United, FAA, a tower, surface radar, FlightAware...) instead of "tracked here". History now saves each actual time's source; flights saved before this version (and Flighty imports) show just "Actual". A flight still on your list gets its sources filled in on its next save.

## 4.5.1
- The center button frames every route again. After the airport buttons or Passport, a hidden camera offset was left behind, so later fits came out off-center and zoomed in.
- My Flights frames all your upcoming routes (4.4.0 framed only the coming week).
- With the list pulled down, the center button uses the whole bigger map.
- The Dark map with a CARTO key uses exactly the tile address the old map used.

## 4.5.0
- Fixed: the Dark map ignored your CARTO key (and tile address) from the add-on configuration since 4.2, so CARTO stamped "API KEY REQUIRED" over it. It uses them again.
- Smoother zooming and panning: airport labels, route fixes, airport codes, the airport diagram's runway, taxiway and gate labels, surface traffic and the airplanes are now drawn by the map on the GPU instead of as page elements moved on every frame (hundreds of them zoomed in at a big airport). Taxiway and gate labels that would overlap are thinned out automatically.
- The map draws at most 2x the screen's resolution (iPhones are 3x: less than half the pixels, no visible difference on moving imagery).
- The map buttons and speed pill no longer blur the map behind them (that blur was redrawn on every frame).

## 4.4.0
- The My Flights map shows every upcoming flight's route (it was only the next two weeks, 16 at most). It frames the coming week.
- The sheet has a top stop: let go between the middle and the top and it settles on the nearer one, like peeking and the middle.
- Weak signal:
  - The map library is now served by the add-on (cached on the phone for a year) instead of an outside CDN, and loads in the background: the flight list draws without waiting for it.
  - A flight opens at once from what's already on the phone, and fills in the track, inbound and weather when the add-on answers.
  - Passport, Flight Stats, Search and Airports draw the copy kept on the phone first, then update in place. They still open with no signal at all.
  - Requests give up after 15 s with a message instead of hanging.
  - Data saver (Settings): a quarter of the map imagery downloads, no radar, live position every 15 s instead of 5.
  - No web font download.

## 4.3.0
- One map for the whole app. It's made once and stays up: going between My Flights, a flight, Passport, Airports or a ground stop only swaps what's drawn on it, and the camera glides to the new page's routes. Imagery already loaded stays loaded.
- Flights are on the globe too: zoomed out it's the earth, zoomed in it flattens into a normal map with the airport diagram (runways, taxiways, gates) and live surface traffic, as before.
- Ground stop and delay program maps are on the same map, centers shaded.
- Leaflet is gone; one map library (MapLibre) instead of two.
- Framing leaves room for the map buttons, the speed pill and airport labels; the airport buttons center the airport above the sheet.

## 4.2.1
- The sheet can be pulled down to a peek (just its header over a big map), like Flighty. Pages open at the middle stop; let go between the two and it settles on the nearer one. Scrolling up still covers the map.

## 4.2.0
- My Flights, Passport and Airports are now a real 3D globe (MapLibre): pinch to zoom from the whole earth down to an airport, drag to spin, with the night side and place names. Passport shows airport codes once you zoom in.
- Smoother imagery: coarse tiles stay up while sharper ones arrive, so moving the map no longer shows it loading square by square. The flight page's map keeps a low-detail layer underneath for the same reason.
- Passport's airport dots are smaller when zoomed out.

## 4.1.0
- Airports: the control-tower button on the My Flights map opens every US airport the FAA lists right now (ground stops, delay programs, closures, delay trends, deicing) on a map and in a list, major issues first, your airports marked. Ground stops and delay programs open their scope map. Uses the FAA data already being fetched, no extra calls.
- The detailed timetable is replaced by a short Times card: gate out, takeoff, landing and gate in, each with whether it's actual, an estimate or the schedule, and where it came from (the airline, the FAA, a tower, surface radar, FlightAware). EDCT shows there too.
- Everything is smaller and closer to Flighty's sizes: flight rows, the flight page, cards, map buttons, tab bar.
- Inside the Home Assistant app the map buttons and headers no longer leave room for a status bar that isn't there; the map credit is shorter and sits in the corner.
- Swiping back from Settings (or any page) to a map no longer leaves the map pointed at the wrong place.
- City names drop the state ("San Francisco", not "San Francisco, CA").
- The flight page shows FAA delay trends once (status line and Good to Know), not three times.

## 4.0.0
- New look, modeled on Flighty. Every flight screen is a full-screen map with a sheet over it that you scroll up.
- My Flights: the map shows every route in the next two weeks, the night side of the earth, and the airplane you're on. Each row shows a countdown ("3 Days", "In Air"), the cities, and departure and arrival times in red when late. Connections between your flights show the sit ("1h 12m at FLL").
- Flight page: a colored status line ("Landing in 43m · arrives at gate 1h 12m late"), big times with the old time struck out, and yellow gate and baggage badges. Below that: Good to Know (weather in words with the flight category, FAA status at each airport, time zone change, your record on the route), the inbound aircraft as a timeline, a detailed timetable (gate, taxi, takeoff, flight, landing, taxi in, gate in), and the aircraft. The old details, METARs, alerts, lookup log and screenshot are in sections below. Speed and altitude float over the map in flight.
- Passport (was History): a globe of everything you've flown (drag to spin), passport, delay and aircraft cards, and the list sortable by date, from, to, airline or aircraft. Past flights open on the same sheet as live ones.
- Maps: satellite imagery by default (Dark map in Settings or with the map button), weather radar button, and airport labels with the city.
- Floating tab bar: My Flights, Alerts, Passport, and Search. Settings is the round button with your initial. Settings now has 24-hour time (12-hour is the default), map style, radar, and "Check all flights now".
- System font (SF Pro on iPhone), always dark.

## Flighty fork
- Forked from Flight Tracker 3.22.3 as a separate add-on: slug `flight_tracker_flighty`, image `ghcr.io/eblatner-arch/flight-tracker-flighty`, panel "Flighty". Entities are `sensor.flight_tracker_flighty_*` / `binary_sensor.flight_tracker_flighty_problem`, the browser viewer is on port 6081, screenshots go to `/share/flight_tracker_flighty/`, and the Drive backup folder is "Flight Tracker Flighty (Home Assistant)", so it runs alongside the original without clashing.

## 3.22.3
- Airport layouts download in the background for every upcoming flight, however far out, not only the next 7 days.

## 3.22.2
- Airport layouts download in the background for every flight in the next 7 days (not only flights being watched now), so a map opened days ahead already has its runways, taxiways and gates.

## 3.22.1
- The airplane's direction (when its own heading isn't known) is taken over ~15 km of track instead of ~2 km. The track mixes sources (FlightAware's ADS-B and FAA center radar that reports a little behind); a radar fix landing just behind the last FlightAware point pointed the airplane backwards until the next one.

## 3.22.0
- Pushes about the same program (ground stop, delay program, closure, delay trend) that fire for several of your flights within 20 s go out as one: "EWR: Ground stop · 3 of your flights", the program once, then the flights. EDCTs arriving together (a revised slot list) likewise. Other pushes are unchanged and immediate.
- Fixed in 3.21.9's NAS pushes: the message started with the program's id ("EWR|delay MIA→EWR: …") instead of your flight.

## 3.21.11
- EDCTs and the messages about your flights are written to disk when the add-on stops (an update or restart), not only every 2 min. UA2677's EDCT changes (BNA times 12:01, 12:15, 12:39, 13:47 CDT) each came within minutes of an update to the add-on; one that arrived less than 2 min before the add-on stopped was lost with it.

## 3.21.10
- EDCT changes after a program's first slot list: a controlled departure time is now read from any FAA message shape, not only a delay program's full slot list or a flight block. The flight is the nearest part of the message naming exactly one callsign (a list naming several around one time is skipped), and the program's airport is taken from above it when the flight's own part doesn't name it. UA2677 BNA→EWR got its first EWR EDCT (22:12Z) from the 16:58Z slot list; the later moves to 22:16Z and 22:18Z were never picked up, and the restart for 3.21.9 wiped the captured messages that would show what carried them.
- The messages about your flights (the last 4 of each type) and a new EDCT trail (the last 10 messages per flight that carry a controlled time or slot) are kept on disk, so an update or restart no longer wipes them before the samples are downloaded. In the download as your_flights/edct_trail/<callsign>_<time>_<type>.xml; summary.json lists the trail and how many flights hold an EDCT from each program.

## 3.21.9
- No second push for the same ground stop or delay program when it comes back under another key (from the FAA's SWIM feed vs the NAS status page, or rebuilt after a restart): one program per airport and kind seen in the last 2 h is the same program. Extensions and added centers still push.

## 3.21.8
- SWIM samples download: for every TFMS message type, the last 4 messages that mention one of your flights (your_flights/by_type/), so what the FAA sends about a flight around an EDCT change can be checked.

## 3.21.7
- One route row in Details: the clearance's route once the tower has sent it ("Route (cleared)"); else ATC's; else the filed one. The separate "Cleared route" row is gone.
- "Route (FAA) / FlightAware shows · an older filing" only when the FAA's path really misses the filed route's fixes. Airways and procedures are left out of the comparison (the FAA lists every fix along Q87; the filed route just says Q87), which wrongly flagged UA1643's route.

## 3.21.6
- The EDCT no longer replaces the takeoff estimate: the estimate stays the tower's (or FlightAware's), and the EDCT shows under it in amber ("EDCT 14:59 · EWR program"), so a tower prediction later than the slot is visible next to it.

## 3.21.5
- Lookup log: a clearance message that repeats the clearance with one thing added (the crew's ROGER, a revised EDCT) logs only that ("MCO clearance by datalink: crew answered roger").

## 3.21.4
- Datalink clearances are matched to your flight by the clearance text too (UAL1643 or UA1643), not only by the message's aircraft field: UA1643's MCO clearance never reached the flight while the airline's delivery note did.
- Every clearance message for your flights is kept apart (last 30) and included in the SWIM samples download as your_flights/clearance_NN.xml, so they're not pushed out by the busy tower feed.

## 3.21.3
- Airport layouts download in the background for every airport of a flight being watched (yours, its destination, the inbound's origin), one at a time, so a map opens with its runways and gates already there. Saved layouts are read without waiting on a download in progress, and one airport's download no longer holds up another's.

## 3.21.2
- When the FAA's expected path doesn't follow the route FlightAware shows, the FAA's is shown as the route ("Route (FAA)", its fixes in order) and FlightAware's underneath as an older filing. Checked on UA1102 MIA→EWR: United's flight plan matched the FAA's inland path fix for fix.

## 3.21.1
- Details shows "FAA's path": the fixes on the FAA's own expected trajectory (the dashed line on the map), marked "(differs)" when most of them aren't in the filed route shown above (UA1102 today: FlightAware shows the offshore Y299 filing, the FAA's system has it inland via Q87/Q99).

## 3.21.0
- EDCTs from the FAA's FADT: the full slot list of a ground delay program, re-sent with every revision (where the EWR program's EDCTs came, e.g. UA1643 MCO→EWR). Read for every flight, kept like the others.
- Ground stops and delay programs are attached to a flight only when their time touches it: your flight between its departure and arrival overlapping the program's hours (or your inbound's, for a program at your departure airport). Programs without hours only for flights in the next 12 h. Before, every flight to EWR in the next 60 days showed on the program's map.
- A ground stop or delay program is hidden for a flight once it can't hold it anymore: your flight (and the inbound it would hold) already in the air or done.

## 3.20.13
- The inbound's (and earlier legs') dashed planned route is drawn only until that leg lands; after that only the track it actually flew shows.

## 3.20.12
- Smoother tracks: below 18,000 ft (or under 250 kt) a track point is kept every 5 s from FAA approach and surface radar (15 s at cruise), so departures and approaches follow the real turns; and the drawn line rounds the corners between points.

## 3.20.11
- Lookup log: a check where no source saw the tail (adsb.lol not answering) no longer makes the known tail show again on the next check. Each tail shows once; each reason for no tail shows once.

## 3.20.10
- Lookup log: a transponder or clearance line shows only when it says something new about that airplane (a different tail, or a different reason for none), whichever source saw it. Checks that add nothing fold into the previous entry's count.

## 3.20.9
- Airplane pointing backwards: when FlightAware's track had a newer point than the FAA radar fix, the direction was taken from that newer point back to the older fix. The airplane now sits at the newest known position and points along the track from an earlier point; it's only carried forward when the radar fix is the newest.
- Datalink clearances checked against 40 towers: the delivery notes without the dot ("DAL425 001 N193DN KLAX G133", Delta, Southwest, American) now give the airplane and gate; gates read without the leading G (E6, not GE6); "MAINTAIN 5000FT", "XPCT RWY" / "DEP RWY", "DPFRQ SEE SID", remarks like @MEDEVAC and the "./." route shorthand are understood.
- A delay program cancel ("DISREGARD EDCTS") clears the EDCTs it had assigned, and the flight's EDCT with a line in the log.

## 3.20.8
- The datalink clearance's airplane is logged once (and again only if it changes), not on every check.
- The ZNY label sits over Pennsylvania instead of the New Jersey coast.

## 3.20.7
- Ground stop / delay program maps: each center is drawn from all of its FAA boundaries (low and high altitude), filled once where they overlap. Only one was drawn before, which left part of New York center (ZNY) uncovered. The boundaries are fetched again once.

## 3.20.6
- Datalink clearances in the flight-strip format (United at SFO) are read: cleared route, SID and transition, climb via SID / expected altitude, departure frequency, runway, and the EDCT printed after the destination. The airline's delivery note that follows ("UAL444 001 Y C .N14214 P1527 GE6") gives the airplane and gate, so the PDC tail source works there too.
- An EDCT in the clearance becomes the flight's EDCT when the FAA's own assignment didn't reach the app.
- CPDLC clearances with an intermediate clearance limit ("CLEARED TO LCU VIA … AFTER LCU CLEARED TO KIAD") name the destination, not the fix.
- A clearance saved before this version is read again.
- The SWIM samples download keeps one clearance per tower and airline (up to 40), to check the other formats.

## 3.20.5
- Swap on the inbound that keeps its flight number, without adsb.lol: the 5-second position loop records the inbound's tail whenever FAA approach radar sees it (climbing out of its origin, arriving at yours), and a new tail triggers a check of your flight at once.
- Once the inbound has left its gate, the tail seen on it stays the answer for the rest of its flight (its airplane can't change in the air), instead of expiring after 20 min while en route, where the FAA's center radar carries no tail.
- The inbound's own datalink clearance at its origin also names its airplane.

## 3.20.4
- The FAA datalink clearance (PDC) is a tail source: it names the airplane (/AN N12345) for your flight at your departure airport, usually 30-60 min before departure. Trusted next after your own transponder; if it differs from what the app had, you get the aircraft swap alert ("from FAA datalink clearance"). A clearance from another day's flight with the same number is ignored. Airports without PDC simply don't add this signal.
- adsb.lol's route lookup also waits out the pause after adsb.lol stops answering.

## 3.20.3
- The airplane points the way it's flying when the position comes from FAA center radar (which sends no heading): the direction is taken from its track.
- Between the FAA's once-a-minute en-route fixes, the map carries the airplane forward at its speed and heading (up to 2 min), so it moves smoothly without extra lookups.
- adsb.lol is asked only when the FAA radar has nothing from the last 90 s (outside the US, or a gap), at most once a minute per airplane.

## 3.20.2
- EDCTs are kept for every flight, not only the ones being watched. The FAA assigns them once, when a ground delay program is issued (UA444 SFO→SAN got its EDCT from the SAN GDP at 06:51 PDT, before it was being watched), and doesn't send them again. Kept on disk for 12 h (written at most every 2 min), so a restart doesn't lose them; a flight you start watching picks up its EDCT at once.
- EDCTs also read from flight-data messages that carry a controlled departure time.
- When the departure tower's system shows a flight is held for an EDCT but the time hasn't reached the app, Details shows "EDCT: assigned".
- The SWIM samples download now includes examples of every message that carries an EDCT.

## 3.20.1
- The big map on the Flights screen now moves the airplane every 5 s too (before, only the flight page did; on cellular the Flights screen could sit still for minutes).
- A position request that hangs on a weak signal is dropped after 8 s instead of stalling the updates.
- adsb.lol not answering no longer holds up the FAA radar positions: it's asked on its own thread with a short timeout, and after a failure the app waits (20 s, doubling up to 5 min) before asking again.
- The lookup log says "adsb.lol not answering" instead of a raw connection error.

## 3.20.0
- Live position every 5 s: airplanes taxiing, in the air or landing (yours, and your inbound in the air) move between flight checks. Near airports from FAA approach and surface radar (every few seconds, no extra network); en route from adsb.lol every 30 s (the FAA's center radar only reports about once a minute). The flight page fetches just the new position and track points and repaints the map in place.

## 3.19.3
- Faster loading: the flights list no longer carries each flight's SWIM route drawing, clearance text and time sources (the flight page loads them); a flight page no longer downloads the tracks of the airplane's earlier legs (only the aircraft page does) and shows the latest 40 lookup-log entries with a "Show older" button. A typical flight page is about a third of its old size.
- Live updates redraw at most every 2.5 s, so frequent SWIM changes don't make the phone stutter.

## 3.19.2
- A ground stop or delay program the FAA cancels (SWIM) now disappears right away and stays gone: the NAS status page lags several minutes and was bringing it back. A new program at that airport still shows.
- Fix: back swipe after opening a program map could land on that map again (the map link changed the page address); it's now an in-app step like every other link. The program map draws on canvas, so it no longer stalls while loading.

## 3.19.1
- Fix: the ground stop / delay program map broke with "Map container is already initialized" when a live update re-drew the page; the map is now kept across updates.

## 3.19.0
- Ground stop and delay program cards open a map ("Map ›"): the en-route centers whose departures it holds are shaded (red for a ground stop, amber for a delay program) with their names, the program airport is marked, and your departure (or your inbound's) shows held, not held or airborne. Center boundaries come from the FAA's aeronautical data, fetched once and kept for 90 days.

## 3.18.0
- EDCTs from FAA SWIM: when a ground delay program or ground stop gives your flight an expected departure clearance time (or changes it), you get a push ("UA 698 EDCT 23:45 · SFO→EWR · EWR program · 40 min after scheduled takeoff"), the takeoff estimate shows it ("from FAA EDCT"), and the details show the EDCT, the earlier one and the arrival slot. New "EDCT" notification under NAS, on by default.

## 3.17.3
- SWIM ground stops: delays so far and the FAA's expected average (checked against tonight's real LAS ground stop).

## 3.17.2
- Lookup log: takeoff and landing estimates (and the landing time) are tracked too, so when SWIM moves them the log shows the change and where it came from ("Takeoff estimate 22:53 → 22:57 via SFO tower").
- Map: the XPDR label sits centered in its button.

## 3.17.1
- Map: once the inbound has arrived (or your flight has left the gate), centering frames only your own route; the inbound's line stays, faded.
- Map: surface traffic is drawn from zoom 12 in, so zoomed out its callsign tags don't pile up over the route.

## 3.17.0
- NAS status woven from two sources: ground stops and ground delay programs come from FAA SWIM the moment they're issued, extended or cancelled (with average/max delay, reason and departure scope), and the flights they touch are checked right away; the NAS status page still supplies delay trends, closures and deicing, plus advisory links. One program keeps one alert whichever source reports it first, and a SWIM cancel isn't undone by an older page read. Each NAS card says where it came from.

## 3.16.1
- Datalink clearance (PDC / CPDLC DCL) from STDDS on the flight page: cleared to, departure procedure, initial altitude, departure frequency, expected runway, squawk, EDCT revisions, the tail the clearance went to, the pilot's response, and the full cleared route. Also in the lookup log.

## 3.16.0
- Map: the route ahead is the FAA's trajectory along the route ATC has cleared (FAA SWIM), updated with every amendment and clearance, drawn from the airplane onward so flown track, position and the (new) route ahead read as one line; fix names show from zoom 8. FlightAware's filed route is the fallback.
- Map: takeoff and landing buttons jump to the departure or arrival airport zoomed in to see the surface traffic (they replace the runway button).

## 3.15.16
- Map credits restyled: small, dim and translucent in the map's colors instead of a bright strip; the Leaflet tag is gone (the required OpenStreetMap and CARTO credits stay).

## 3.15.15
- Lookup log entries are stamped when the check finishes (after the FlightAware page load), so news that arrived during the check no longer looks like it came before it happened.

## 3.15.14
- After landing, the arrival time holds the last estimate (or takes United's gate time once United updates after landing) instead of jumping back to FlightAware's.
- Lookup log: SWIM lines only show what's new since the previous line; no more "update, nothing new" or the same estimate every minute.
- Tower states in plain words ("taxiing in" instead of "ama taxi in").

## 3.15.13
- Airport map restyled for contrast: taxiway labels look like taxiway location signs (yellow on black, boxed), runway labels like runway signs (white on red), taxiway pavement in neutral gray with the yellow centerline only at zoom 17+, and surface aircraft brighter.

## 3.15.12
- Airport map: taxiways drawn at their real width (about 75 ft) with a yellow centerline, like the paint on the ground.

## 3.15.11
- Airport map: runways are drawn lighter, at their real width at every zoom, with a dashed centerline.

## 3.15.10
- Surface map: targets the radar labels "UNKN" (seen by radar only, no transponder reply) no longer count as identified, so the XPDR filter hides them and ID doesn't tag them "UNKN".

## 3.15.9
- Maps: never fall back to OpenStreetMap's own tile servers (they block apps: "Access blocked"). If CARTO tiles won't load the map steps down to keyless CARTO, then Esri's gray map. A source is only abandoned when it loads nothing, not on a few bad tiles. The keyed CARTO address no longer asks for retina tiles.

## 3.15.8
- Surface traffic shows whenever you zoom the flight's map in on its departure or arrival airport (zoom 13+), at any phase of the flight, and loads right away when you get there.

## 3.15.7
- Arrival estimate in the air uses only estimates worked out after takeoff (the tower's pre-departure one still assumed the schedule).
- The shown arrival only moves when the estimate changes by 2+ minutes, so the log isn't a new line every minute.

## 3.15.6
- Lookup log: transponder checks name the source that actually answered ("EWR surface radar", "N90 approach radar", or adsb.lol when the FAA had nothing).

## 3.15.5
- Surface map: an ID button shows every aircraft's callsign next to it (squawk when there's no callsign). Remembered on that device.

## 3.15.4
- Map tiles: the CARTO key goes in the address CARTO documents (rastertiles …?key=), so tiles load without the "API key required" mark.

## 3.15.3
- Map tiles: optional API key and tile address in the Configuration (CARTO or another provider).

## 3.15.2
- FAA SWIM: callsigns and airports no longer watched are forgotten after 12 hours, so memory stays flat over months.

## 3.15.1
- Surface map: an XPDR button filters to aircraft with transponders on (the default) or shows everything the surface radar sees, including vehicles and untransponded targets. The choice is remembered on that device.

## 3.15.0
- FAA radar first for live positions: approach radar (every ~5 s near airports) and airport surface radar give the position and the airplane itself (its transponder address decodes to the N-number, no lookup). adsb.lol is still used en route, for foreign aircraft and outside the US.
- Surface radar events on the flight: landing and takeoff to the second with the runway, runway exit, onto/off the ramp. Wheels up/down now come from surface radar first, then the FAA, then the airline.
- Tower departure clearance time and gate on the details page.
- United's own gate-arrival time when it reports the flight complete.
- The surface map leaves out aircraft still in the air on approach.
- TFDM keep-alive messages are ignored.

## 3.14.3
- The lookup log says in plain words who reported what, in local time ("FAA: took off 22:19; United: pushed 21:53; EWR tower: landing est. 22:49").
- Each time on the flight page says where it came from (FAA, United, EWR tower, FlightAware), and log changes show "via".

## 3.14.2
- SWIM news (takeoff, landing, diversion, a tower state change) now updates the flight within seconds without waiting for a FlightAware page load; the page follows 20 s later.
- Tower (TFDM) actual off-block and in-block times are used when present.
- Map: your airplane isn't drawn twice when it's on the surface radar.

## 3.14.1
- Maps use CARTO's OpenStreetMap tiles: current (EWR's new Terminal A) and detailed down to zoom 20.
- Zoomed in on one of your flight's airports, the map labels runways and terminals (zoom 14+), taxiways (15+) and gates (16+), from OpenStreetMap, fetched once per airport and kept for a month.
- Surface traffic labels restyled to match the app.

## 3.14.0
- FAA SWIM now takes priority: the FAA's takeoff and landing times, United's own push time and gate-arrival estimate, and in the air the best landing estimate (the tower's at TFDM airports like EWR, else the FAA's).
- Route: the details show the route ATC has on file (with amendments like a shortcut, and the previous route), replacing FlightAware's copy.
- A SWIM takeoff, landing or diversion refreshes the flight and alerts right away instead of waiting for the next check.
- TFDM tower data in the details: departure runway, departure fix, predicted delay, estimated takeoff and taxi time; arrival runway and landing estimate.
- STDDS (optional third subscription): live surface traffic on the flight's map while it's on the ground at an airport with surface radar; a runway button zooms to the airport.
- SWIM facts are saved on the flight, so they survive restarts and long flights.

## 3.13.1
- TFDM: its own connection URL (ems3) and password fields.

## 3.13.0
- FAA SWIM: optional second subscription, TFDM (tower surface data). Set its queue and VPN in the Configuration; it uses the TFMS login unless given its own. Messages are counted and sampled (not used yet) so the parser can be built from the real feed.

## 3.12.9
- FAA SWIM samples: counts messages sent by each airline itself and keeps up to five sent by United.

## 3.12.8
- FAA SWIM: the flight on after a diversion (UA2127 MDT→EWR) now matches. The FAA keeps the original departure time on it, which the 6-hour check used to reject.

## 3.12.7
- FAA SWIM: ignores the FAA's automatic "still not departed" re-timings (every 5 min for a filed flight that hasn't left); they carry no news and a placeholder ETA.

## 3.12.6
- FAA SWIM: reads the times the airline itself files with the FAA (gate out, off, on, gate in) and logs them for your flights.

## 3.12.5
- FAA SWIM: reads actual takeoff and landing times, the FAA ETA and the diversion flag from TFMS messages; the flight log shows them. Parser checked against real feed samples.

## 3.12.4
- FAA SWIM certificate check fixed ("unable to get local issuer certificate"): the trust folder now holds all of Debian's roots plus the intermediate certificate the FAA server points to (fetched from its certificate's CA Issuers address), hashed with openssl

## 3.12.3
- FAA SWIM: the first connection gives up after three tries and shows why (with a hint for login, certificate, network or queue problems) instead of sitting at "Connecting…"; it then tries again after a pause. Reconnecting after a drop still never gives up

## 3.12.2
- Settings → FAA SWIM → Download sample messages: a zip with up to three raw messages of every type the feed has sent, the last 20 that matched your flights, and a summary of counts and what was read from them

## 3.12.1
- FAA SWIM connection set up the way the FAA's Python JumpStart kit does it: credentials as connection properties, retry forever, certificate checked against Let's Encrypt's ISRG Root X1

## 3.12.0
- FAA SWIM (TFMS) feed, optional: with your SWIFT portal subscription's username, password and queue in the Configuration, the add-on stays connected to the FAA's live flight data, keeps only messages for flights you're watching (and their inbounds), and marks a diversion the moment a flight plan is amended to a new destination. SWIM messages show in the lookup log; Settings → FAA SWIM shows the connection and message rate. Blank = off

## 3.11.0
- Flightradar24 and AeroDataBox removed entirely (both block automated readers). Their settings are gone; tails come from ADS-B (your inbound, its earlier legs, your own transponder), your earlier leg on a turn, and AeroAPI; diversions from FlightAware's destination and route

## 3.10.2
- A ground stop or ground delay program at your departure airport only pushes when your inbound is known, hasn't taken off, and is inside the program's scope (or the scope can't be told). No inbound known, or an inbound from outside the listed centers, no push (it still shows on the flight's screen)

## 3.10.1
- AeroDataBox diversion check is off by default: its site answers the page reader with "Verification required" (the lookup log now says so instead of "no flight data read")

## 3.10.0
- Recovery flights are followed automatically: when a flight you track diverts and lands at the diversion airport, the same flight number from there to the original destination is added and found (UA2608 IAH→EWR diverted to ABE → UA2608 ABE→EWR), with a push "UA 2608 continues ABE→EWR" (Alerts → Recovery flight followed). It's yours (kept in History, paired with the diversion) or a friend's, like the diverted flight
- If your work calendar already has that leg, nothing is added; if the calendar lists it later, the calendar's copy wins and the automatic one is removed

## 3.9.5
- Two airplanes broadcasting the same flight number at once (a late earlier leg still flying or holding): ADS-B now picks the one with the tail we know, otherwise the one nearest where this flight should be (its last tracked position, or along its route), for your flight, your inbound and the airplane's earlier legs

## 3.9.4
- History-list lookup: if a route appears twice on the date, it takes the leg closest to now

## 3.9.3
- A flight you add that isn't on the flight number's main FlightAware page (a diversion's recovery leg like UA2608 ABE→EWR) is found through FlightAware's history list for the number, which links every leg by route and date (…/UAL2608/history/20261017/0123Z/KABE/KEWR)

## 3.9.2
- AeroDataBox reader waits for the page's search to finish ("Searching…" gone, up to 45 s) before reading and taking its screenshot

## 3.9.1
- A flight you add that AeroAPI doesn't have (like a diversion's recovery leg, UA2608 ABE→EWR) is now looked up on FlightAware's page instead of waiting: the page often shows it long before AeroAPI does, and it's free. The "Not found" note says it's checking there

## 3.9.0
- AeroDataBox diversion check (free, no key): while your flight is in the air, its page for the flight number is read every 15 minutes (Settings → Tail and position sources → AeroDataBox diversion check; 0 turns it off). When it shows a different arrival airport, the flight is marked diverted right away, often before FlightAware. Each read is in the lookup log (purple tag) with what it found, and a screenshot
- Fix: your own flight's live ADS-B position (used for the map while you're flying) was never fetched since 2.6.0, because of a name clash in the code; it is now

## 3.8.5
- "Check AeroAPI now" on a flight's page: one paid query on demand (counted in the monthly budget, always allowed past the per-flight limit). Its answer goes in the lookup log and a full check follows
- After a diversion every message uses the real route (LAX→MDT), not the planned one
- A flight that picks up a new FlightAware record mid-trip (a diversion) keeps its tail number
- Lookup log shows a source's note next to the tail it gave

## 3.8.4
- Diversions are also caught from the filed route: when ATC amends it to end at another airport ("KLAX DCT RIC261040 DCT KMDT" on a flight planned to EWR), it counts as diverted even before FlightAware changes the destination. Routes that end at an arrival procedure are left alone

## 3.8.3
- Diversions: a flight headed somewhere other than its planned arrival (LAX→MDT instead of LAX→EWR), or "cancelled" after it already took off (how AeroAPI marks the original), is a diversion. It shows Diverted with a "Diverted to MDT (planned EWR)" banner, pushes "UA 2127 diverted to MDT" once (no more "cancelled" then "back on"), keeps being followed to the gate, and goes into History as planned EWR, diverted to MDT
- A flight you added keeps the arrival you entered as its planned airport

## 3.8.2
- NAS cards and pushes no longer add "already airborne — not held" or "doesn't hold … leaving" lines

## 3.8.1
- NAS pushes only while they can still hold your flight:
  - Ground stops and ground delay programs at your arrival airport, and departure delays at your departure airport: only until you take off. Once you're airborne, none of them push
  - A ground stop or ground delay program at your departure airport only matters through your inbound: it pushes only while the inbound hasn't taken off (or isn't known yet)

## 3.8.0
- Faster loading on slow connections:
  - The app draws right away from what it showed last time, then updates when the add-on answers (no blank page while a weak signal catches up)
  - app.js, the styles and icons are kept on the phone until an update changes them (they were downloaded again on every open); the page itself and the flight data answer "not changed" in a few bytes when nothing moved
  - Fonts no longer hold up the first draw
  - On the direct port, everything goes compressed (through the Home Assistant sidebar, Home Assistant already compresses)
- If anything looks wrong after updating, the previous release is kept on the `restore-3.7.9` branch

## 3.7.9
- adsb.lol: more time for the connection itself (its TLS handshake is slow when it's busy and was timing out at 6 s)

## 3.7.8
- Inbound card: the bar fills once the inbound is at the gate, and it says "At the gate" instead of "Due at"
- Average arrival in words ("usually 15 min early") on the flight, History flight and Search lines; the Stats tile notes that minus is early

## 3.7.7
- Double-tap-and-slide zoom no longer blanks the map: the tiles on screen are scaled while you slide (the way a pinch works) and it settles on a whole zoom level when you let go

## 3.7.6
- adsb.lol reads retry once with a longer wait when adsb.lol is slow (read timeouts), and the last tail seen is kept meanwhile

## 3.7.5
- The lookup log shows why an adsb.lol read failed ("error: …"), for the inbound and your own flight

## 3.7.4
- The earlier-leg check is confirmed against the flight-number history FlightAware already sends with your flight's page (no extra lookups, no AeroAPI): an earlier leg into your airport that FlightAware doesn't show today means adsb.lol's route is stale and it's ignored; one FlightAware shows counts even when adsb.lol has no route

## 3.7.3
- adsb.lol routes are crowd-sourced and can be stale: one is only used when it contains your exact leg (dep→arr)

## 3.7.2
- adsb.lol route lookup sends the headers its docs page sends (a plain request gets an empty "201"), so the earlier-leg check (e.g. DFW-EWR-MCO) actually gets routes

## 3.7.1
- The earlier-leg guard no longer depends on adsb.lol knowing the route: before pushback, an airplane with your flight number that isn't the one your inbound's own transponder shows is not taken as your tail; it goes to AeroAPI as a possible swap instead (the lookup log says so). The route lookup also retries without a position

## 3.7.0
- Your flight's own transponder is only believed when it's really your departure. A flight number can fly an earlier leg into your airport (UA1268 DFW→EWR, then yours EWR→MCO) and that airplane keeps broadcasting the number after landing. adsb.lol's route for the number (DFW-EWR-MCO) shows when there's an earlier leg; then, before pushback, the airplane must be on the ground at your airport and be the same airplane your inbound's transponder shows. The lookup log says why one was ignored
- Once your inbound has left its gate, the airplane can't change without a new inbound number (which FlightAware catches), so the airplane's day isn't re-read from FlightAware pages and Flightradar24 isn't asked any more; adsb.lol keeps following the inbound for the map
- Flightradar24 is off by default (it now shows a Cloudflare "verify you are human" page to the reader); if turned on, a captcha is logged as such instead of "this departure isn't listed"
- Arrival-time alerts only once you're airborne. Before takeoff the departure time carries any real delay, and FlightAware's early arrival estimates jump around
- The airplane on the map sits on its line: live ADS-B fixes extend the drawn track between FlightAware's track updates (yours and the inbound's)
- Maps: double-tap and hold, then slide down to zoom in or up to zoom out; a double tap zooms in a step
- Smoother edge swipe back: the page follows your finger and slides away, and the previous page slides in once it's ready
- Flighty import leaves out flights that haven't flown yet (and removes any an earlier import brought in)
- History: a flight without a track has "Copy for track backfill"; Search has "Copy N without a track for backfill". Paste into the Backfill tracks workflow's new flights box to fetch just those

## 3.6.1
- Search: From, To, Either airport, Route and Tail are typed boxes with suggestions (a partial code matches what starts with it; routes as EWR-FLL, EWR FLL or EWRFLL; tails with or without the N). Month is Jan–Dec, combined with Year when you pick one

## 3.6.0
- History → Search: type a flight number, airport, route (EWR-FLL), tail, aircraft, month or day, or `>30` / `<-5` for minutes late/early; tap Late 15+/30+/60+, On time, Early, Diverted, Cancelled, No track; More filters for year, month, from, to, either airport, route, aircraft, tail, departure time, day of week, a delay range, and sort (newest, oldest, latest, earliest, longest). Shows the count, on-time %, average delay and distance of what matches
- Every stat is a link: tap a route, airport, aircraft, tail, time-of-day bar, On time, Early, 30+ late or diverted and see those flights
- Back (‹ or the edge swipe) returns to the page you came from at the same scroll position, filters included, instead of the top
- The Drive pill turns amber the moment you change something (flight added or removed, settings, alert rules, imports), then green once the upload is done

## 3.5.6
- Imported tracks mark the flight "flown track saved" and are saved to History right away

## 3.5.5
- Drive pill updates on every page (it stayed amber on Settings after the backup had gone up)

## 3.5.4
- Importing a tracks .zip that got cut off in the download (iOS Safari does this) keeps every complete track in it and says the rest is missing, instead of failing with "File is not a zip file"

## 3.5.3
- Backup card text matches the new timing

## 3.5.2
- Drive backup goes up about 15 s after any change: a flight added, removed or finished, History imported or deleted, alert rules or settings changed (a burst of edits is one upload). Failed uploads retry after 2 min; the daily backup still runs
- Deleting a lot of History keeps the previous Drive backup as "Flight Tracker backup before delete <date> (<n> flights).zip", so a mistaken delete can be restored
- Never writes into a file or folder that's in the Drive trash (or was moved out of the folder): it checks first and makes a fresh one

## 3.5.1
- Drive pill next to Live: green when backed up, amber when changes are waiting (uploads within 10 min), pulsing while uploading, red on a problem. Tap it for Settings → Backup. On narrow phones it's just the cloud icon

## 3.5.0
- History → Import also takes the tracks .zip from the flight-track-history Backfill tracks run (the GitHub artifact download works as is). Adds the flown track to each past flight that doesn't have one

## 3.4.0
- History → Export & delete: delete just the flights imported from Flighty (to re-import from scratch), delete all of History, or export a CSV in Flighty's columns
- Google Drive backup (Settings → Backup), same setup as the OOOI Flight Logger: your own Google client (the logger's works), Connect Google with a code at google.com/device. Uploads "Flight Tracker backup.zip" (all of History with flown tracks, plus your alert and tracking settings) and "Flight history.csv" within 10 min of a History change and once a day
- Restore from Drive or from a downloaded backup file; restoring adds what's missing and keeps what's here
- New options in the Configuration tab: google_client_id, google_client_secret, drive_folder

## 3.3.0
- Diversions are one journey: the diverted flight's lateness is when you finally reached the planned airport (via the continuation leg) against the original schedule, e.g. FLL→EWR diverted to IAD, into EWR 7h 26m late. The continuation leg (IAD→EWR) shows actual times only, links back, and no longer counts as its own 446-min-late flight in stats or route history. A diverted flight's distance is to the airport it actually landed at
- Add a past flight: the date can be up to 10 days back. AeroAPI finds it, one FlightAware page load adds the track and gates, and it goes straight into History (Mine)
- The date field no longer runs off the right edge on iPhone
- Live updates reconnect right away when you come back to the app, instead of waiting for the old connection to time out; a dead connection is also noticed within about 35 s

## 3.2.2
- Your calendar is read 60 days ahead instead of 3 weeks (Settings → Watch window → Show schedule ahead, 7–180 days). Showing far-off flights costs nothing: checks still only start at the watch window

## 3.2.1
- No changes (test update for diagnosing Home Assistant updates)

## 3.2.0
- ADS-B on your inbound: while it's taxiing or flying (or due to be), its transponder is read every 3 min (Settings → Tracking → Tail and position sources; 0 turns it off). A different tail than the one we have triggers a full check right away, and the airplane actually flying your inbound now wins over Flightradar24 and AeroAPI
- Lookup log shows what each tail source said on every check, even when nothing changed: Flightradar24 (tail, "no tail listed yet" or "not listed") and adsb.lol (your inbound, earlier legs, your own flight near departure). adsb.lol and Flightradar24 have their own tags
- Settings and Notifications are grouped into collapsible sections (they remember open/closed); the Notifications groups show how many alerts are on

## 3.1.0
- Tail swaps without a new inbound flight number: Flightradar24's schedule page for your flight number (it lists the airline's tail assignment for upcoming flights) is checked every 15 min from the watch window until pushback (Settings → Tracking; 0 turns it off). Calendar and Manual flights only
- It also runs right away when FlightAware shows a different aircraft type (e.g. 739 → B39M), a different inbound, or a different airplane flying into your inbound
- The airplane flying in on ADS-B is now used even when AeroAPI already gave a tail, so a swap on the same inbound number shows as soon as that airplane is in the air
- Which tail wins: your own transponder; then the newest of Flightradar24, your own earlier leg on a turn, and AeroAPI; then the inbound seen on ADS-B (when Flightradar24 has no tail yet). AeroAPI is only re-asked when none of the free sources explain a change
- Flightradar24 checks appear in Settings → page checks with a screenshot

## 3.0.0
- **History tab** (bottom bar): every Calendar and Manual flight is saved when it finishes, with gate and runway times, delays, gates, aircraft, tail and the flown track. Friends' flights aren't saved
- **Stats**: flights, distance, hours, airports, on-time rate, average delays, delay by time of day, most delayed routes, most-flown routes/airports/aircraft/tails, records. By year or all time
- **Flighty import**: History → Import, pick the .xlsx or .csv export. Times are read in each airport's local time; importing again is safe
- **Notification history**: History → Notifications, searchable and grouped by day. The Flights screen only shows the last 12 hours of alerts and the last 18 hours of finished flights
- **Calendar / Manual / Friends** replace My legs / Deadheads / Followed. Flights added with + are yours (Manual, tracked and kept) or a friend's; switch on the flight page. Notification switches carry over: My legs → Calendar, Deadheads → Manual, Followed → Friends. Deadheads in the calendar are always tracked
- **Tracking continues after takeoff** until the arrival gate, every 10 min in the air (Settings → Tracking) and every few minutes near landing. New Landed and At-the-gate alerts
- **Turns**: when your own earlier flight brings the airplane (EWR–MIA–EWR), a tail change found on that leg now carries to the return leg without another AeroAPI call
- Live flight page shows how often you've flown the route and that tail
- Bottom tab bar: Flights, History, Alerts, Settings
- Airports renamed in some apps (DJT for West Palm Beach) are recognised

## 2.12.2
- Pushes carry a custom icon (white airplane on the app's indigo): shows on Android now, and on iPhone once the Home Assistant iOS app ships custom notification icons (planned for 2026.8). Older apps ignore it

## 2.12.1
- Swipe in from the left edge to go back (to wherever the page's ‹ link goes). The page follows your finger; let go past about a third of the way to go back. Works over the map too

## 2.12.0
- The add-on Configuration tab only has setup and API items now: schedule file, airline code, notify service and link, AeroAPI key/budget, Gemini key/model, browser viewer, and the advanced pattern/time zone
- New Tracking settings in the app (wrench page): watch window, deadheads, check intervals, NAS interval, live ADS-B positions. Your current values carry over
- Notification settings that were also in the config (gate/swap windows, delay thresholds, turn minimums, progress and urgency switches) live only on the bell page, where they already were. Followed flights are added with +

## 2.11.14
- Map dragging is now switched on per touch: only a touch that lands inside a map's visible box can drag it; any other touch turns that map's dragging off before the map sees it

## 2.11.13
- Maps show one flight plus its own inbound only: your flight's map shows the inbound, and the inbound's page shows the leg before it (if that hasn't arrived). No more whole chain on one map

## 2.11.12
- Fix (again): a swipe starting just below a map could still drag it on iPhone. Touches that start outside the map's visible box are now ignored by the map before it can react, and the route layer is no bigger than the map

## 2.11.11
- Fix: a swipe starting just below a map still dragged it on iPhone. Leaflet's route layer is drawn 10% larger than the map and was catching those touches; routes, markers and labels now ignore touches (dragging the map itself is unchanged)

## 2.11.10
- One finger moves the map again (2.11.9's two-finger mode is gone)
- Fix: swipes that started below a map could drag the map. Maps are now hard-clipped to their box, so the off-screen part of the map can't catch touches

## 2.11.9
- On phones, scrolling over a map scrolls the page instead of dragging the map away. Move the map with two fingers (pinch to zoom still works); a one-finger drag shows a short "Use two fingers" hint

## 2.11.8
- A followed flight that isn't found says so: status "Not found", no made-up times or 0m duration, and a banner saying where the flight number actually flies ("UA 1859 flies IAH→AUS, not HOU→AUS")

## 2.11.7
- Maps show the airplane's earlier legs that still matter: your flight's map adds the inbound's inbound (and further back) while they haven't arrived, and each inbound page shows the leg before it. Stops at the leg the airplane is flying now; arrived legs aren't drawn
- Map tile seams: base-map tiles overlap by half a pixel (drawn normally, so no bright lines) to cover Safari's intermittent hairlines

## 2.11.6
- Delay trends only count where they affect the flight: departure delays at the airport you leave, arrival delays where you land (or where your inbound is still headed). An ORD departure delay no longer shows or pushes for EWR→ORD
- Delay-trend cards on the Flights screen say which flight they're for when you're watching more than one
- Weather: airports on a newly added or newly watched flight get their METAR within a minute instead of waiting up to 10; the flight page says "no METAR yet" instead of leaving the airport out

## 2.11.5
- "Inbound departure delayed" is now "Inbound arriving late": it compares the inbound's estimated arrival at your airport with its scheduled arrival, not when it leaves its origin. The push includes the expected turn

## 2.11.4
- Fix: the add-on crashed on start after 2.10.1 (KeyError max_sched_turn) while reading the removed short-turn setting

## 2.11.3
- FAA delay trends at your airports show at the top again, as a quiet gray card with an amber edge (below any ground stop or program), not as a red alert

## 2.11.2
- Ground stops and delay programs hold flights headed to that airport, not ones leaving it. A program at your departure airport only matters for an inbound that hasn't taken off; the card and push say "doesn't hold departures from EWR"
- A program that doesn't hold you or your inbound is still shown at the top, but toned down (gray card, amber label) instead of red
- FAA departure/arrival delays are shown as "delay trend" (avg 15 min and increasing), aren't treated as a problem with your flight, and no longer push by default (switch them back on under Delay trends)

## 2.11.1
- Ground stops: an inbound (or your own flight) that's already airborne isn't held, so the card says "already airborne — not held" in green instead of "includes", and its center isn't highlighted

## 2.11.0
- NAS status now comes from the FAA's live airport-events feed (the same data nasstatus.faa.gov shows), including ground-stop scope, probability of extension and the advisory link. The older XML feed is the fallback
- Ground stops and delay programs show at the top of the Flights screen and the flight page, with the departure centers in scope. Your departure's (or your inbound's) center is highlighted, and the card says whether the program includes it — or doesn't include it yet
- Every ground stop at either airport pushes, whatever its scope; the push says whether it includes your departure or inbound. A ground stop or delay program also pushes when it's extended or expanded to more centers
- NAS applies to followed flights too (each NAS event has a Followed switch on the Notifications page, on by default)

## 2.10.2
- Short turn: a turn that was skipped because of a setting no longer counts as already sent, so changing the setting pushes it on the next check

## 2.10.1
- Flight page shows times the same way as the Flights screen: big Departs/Arrives with green (early) or amber (late) and the scheduled time struck through; takeoff and landing below in the same style
- "Inbound running late" is now "Short turn": it pushes whenever the turn is under your minimum, even if the inbound is on time or early and however long the scheduled turn was. The banner reads "Short turn: 58 min"

## 2.10.0
- The first AeroAPI lookup is followed immediately by the FlightAware page check (comparison and inbound aircraft) instead of waiting for the next cycle, so the inbound shows up right away

## 2.9.9
- Fix: changing pages reloaded the whole app (blank "Loading…" flash). Navigation now stays inside the page and never changes the address, so Home Assistant doesn't reload the panel
- The Flights map draws immediately from the last data instead of appearing blank first

## 2.9.8
- Fix: the screen blinked on every live update. Updates now patch only what changed in place, so the page, scroll position and maps stay still

## 2.9.7
- Fix: light lines across the map. Tiles no longer use Leaflet's plus-lighter blending (which brightened tile overlaps), the earlier overlap tweak is removed, and the map background matches the tiles

## 2.9.6
- Flight card says Departed once the airplane pushes back, and Landed / Arrived on the arrival side

## 2.9.5
- Fix: AeroAPI was queried a second time because FlightAware's page and AeroAPI write the same inbound's ID differently.
  The inbound is now compared by flight number and scheduled departure, and there's no re-query when the page shows
  the same tail AeroAPI gave. The log names both inbounds when a real change triggers one
- LIVE indicator in the header: green while the page is receiving live updates, pulses on each one

## 2.9.4
- Fix: long flights lost the start of their track (only the most recent points were kept). Tracks are now thinned evenly
  over the whole flight; legs saved the old way are fetched once more

## 2.9.3
- Fix: an earlier leg saved while it was still flying could freeze with half a track. A leg is now only frozen once it
  has been fetched after it arrived
- "Arrived" now needs an actual arrival time or a status that says Arrived/Landed
- Each leg of the aircraft's day shows when its data was last fetched

## 2.9.2
- Fix: tapping a push opened the default dashboard. It now opens the Flights panel (the same address as the sidebar entry),
  with a fallback when the add-on can't look itself up, and a `notification_url` option to set it by hand
- Tools shows where tapping a push will take you

## 2.9.1
- Check interval uses the earlier of scheduled and estimated departure, so a delay never slows checks down
  (e.g. 3-minute checks start 45 min before the original departure even if it's now 1.5 h late)
- Fix: hairline seam across the map on iPhone; map labels moved to their own layer

## 2.9.0
- Live page: the add-on streams a signal whenever anything changes and the open page updates in place — no reloading
  (falls back to checking every 30 s if the stream can't get through)
- Maps keep your zoom and pan through updates; only the aircraft, tracks and routes are redrawn
- Map zoom and center buttons no longer draw over the header

## 2.8.0
- Tap the inbound card to follow the airplane's day backwards: your inbound, its inbound, and so on, each with times,
  gates, delay and a map, plus a strip of the whole chain to jump between legs
- The chain stops at the first leg that has arrived (or that the airplane is flying right now); finished legs are never
  reloaded, open ones refresh every 10 minutes

## 2.7.2
- The viewer port (6080) opens the browser viewer directly instead of a file listing
- Optional direct port for the app (8099, off by default) for use outside the Home Assistant app

## 2.7.1
- New icon and logo (add-on store, browser tab, home-screen icon)

## 2.7.0
- New Notifications page (bell button): 37 events, each with on/off, which flights (my legs / deadheads / followed),
  how close to departure it starts pushing, urgent (time-sensitive) and its own thresholds
- New events: terminal change, earlier than scheduled, reinstated after cancel, aircraft type change, inbound departure
  delayed, different inbound linked, per-type NAS (ground stop / GDP / delays / closure / other), IFR and gust alerts,
  filed route change, crew schedule changes (next 3 days), AeroAPI budget, page checks failing, schedule file stale
- Held-back gate pushes catch up when their window opens, with the gate at that moment
- Existing Configuration-tab notification settings become the starting values; the page is where to change them now

## 2.6.3
- Aircraft swap pushes only from 2 hours before departure (`swap_alert_hours`); swaps earlier are tracked and shown in the lookup log

## 2.6.2
- The "aircraft identified" push only goes out when "Alert when tracking starts" is on, and never for flights you follow; aircraft swaps still always push

## 2.6.1
- Fix: flights removed (or added) right before an update or restart came back (or went missing); changes now save immediately and on shutdown

## 2.6.0
- Map: center-on-route button
- Flight page: lookup log at the bottom — every check, which sources it used (AeroAPI, FlightAware page, inbound page,
  ADS-B, Gemini) and exactly what changed; checks that change nothing are grouped

## 2.5.4
- A cancelled or diverted inbound always pushes, whatever the scheduled turn

## 2.5.3
- Fix: a tail found by the first AeroAPI lookup showed as "not known yet" on the flight page

## 2.5.2
- Inbound pushes (departed, running late, at the gate, cancelled) only when the inbound is scheduled to land within
  60 minutes of your scheduled departure (`inbound_alert_minutes`); the inbound is still tracked and shown in the app

## 2.5.1
- Gate pushes wait until 2 hours before departure (`gate_alert_hours`); gates are still tracked and shown all along,
  the first push carries the current gate and later changes push immediately. Delays, cancellations, diversions,
  swaps and inbound problems push whenever they happen

## 2.5.0
- Nothing runs for a flight until 18 hours before departure (new default `watch_hours`: 18), then the first look is AeroAPI
- Page checks and screenshots start right after, as the comparison; AeroAPI is asked again only when they show a different
  inbound or a different tail (or, while no tail is assigned, at 6 h / 3 h / 90 min)
- Followed flights without a date: one AeroAPI query finds the next departure, then nothing until 18 hours before it

## 2.4.1
- AeroAPI and tail-number lookup apply to followed flights too, with the same rules
- The first AeroAPI query waits until a flight is within the watch window, even for flights added days ahead

## 2.4.0
- Optional AeroAPI: one query when a flight enters the watch window for the airline's tail and inbound flight;
  retries at 6 h, 3 h and 90 min only while no tail is assigned; one more whenever the free page check links a different inbound
- Monthly budget cap (default $5) with spend and every query shown on the Tools page; stops calling instead of billing past the cap
- Tail priority: your own transponder, then AeroAPI, then the airplane's earlier legs on ADS-B, then FlightAware's page

## 2.3.1
- Screenshots are deleted 48 hours after a flight is done (or when it leaves the list)
- Tools shows Gemini use (today, this month, last call) and screenshot storage; flights read by Gemini carry a GEMINI tag

## 2.3.0
- Adding a flight asks for From and To (and an optional date), so a flight number that flies several legs picks the right one
- One timeline in departure order: your legs and followed flights together, in Flighty-style cards with Today / Tomorrow headings
- NAS status and NAS alerts only for airports on your own flights in the watch window (not followed flights); the NAS sensor counts only those
- `track_flights` entries accept `from`, `to` and `date`

## 2.2.0
- Finds your tail number without FlightAware showing it: follows the airplane's day back
  (inbound, its inbound, …) to the leg that's flying and reads the registration from ADS-B (adsb.lol)
- Confirms it from your own flight's transponder in the last 90 minutes; a different airplane triggers the swap alert
- Push when your aircraft is first identified; the flight page shows where the tail came from and the airplane's day

## 2.1.1
- Stops re-checking the inbound aircraft once it's at the gate; looks again only if your tail number changes or a different inbound is linked

## 2.1.0
- Follow any flight from the app (+ button): flight number and optional date; remove it any time
- Tracking stops once a flight has taken off
- Map tiles are free with no API key (Esri gray canvas, OpenStreetMap fallback)
- Tools page (wrench button): send a test notification, check setup, see which calendar events were read as flights, and every page load with its screenshot
- The image is built on GitHub and downloaded, so installs and updates no longer build on your device

## 2.0.1
- Much smaller image: Python slim base with only Chromium instead of the full Playwright image, so installs finish faster

## 2.0.0
- Rebuilt as a full flight tracker app for your crew schedule (Home Assistant sidebar panel)
- Reads the schedule from the file ICS2GCAL saves; starts watching each leg 12 hours before departure
- Gate, terminal, delay, aircraft swap, cancellation and diversion alerts pushed to your phone
- Inbound aircraft tracking with turn-time warnings
- FAA NAS status (ground stops, ground delay programs, delays, closures) at your airports
- Map with the filed route, flown track, live aircraft and inbound aircraft
- METARs with flight category
- Follow extra flights by number
- Reads FlightAware's page data directly; Gemini Flash-Lite reads the screenshot only as a fallback (API key now optional)
- Sensors: next leg, problem, NAS programs

## 1.2.0
- Default model is now `gemini-flash-lite-latest`
- Browser restarts automatically if Chromium crashes

## 1.1.0
- Live noVNC browser viewer on port 6080
- FlightRadar24 flight and aircraft sources

## 1.0.0
- Initial release
