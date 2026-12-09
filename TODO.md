# TODO — SMA EV Charger v1

Handoff document: what is done, what was decided, what comes next. Keep it
up to date at the end of every milestone.

## Status

- [x] **Milestone 1 — core** (2026-10-28, lot 18): one charger by address,
      user name and password of its web interface, HTTPS with the
      certificate pinned at the first connection, one device per serial,
      state, mode, rotary switch, status, power, current and voltage per
      phase, energy index (guarded) and energy of the session, charge
      current limit; "Stop charging" always available (kept and sent again
      when not sent, sent again when contradicted); start, mode and current
      behind `allow_commands` (off); test, accept and trust buttons; docs
      en/fr, cover. Tested against a simulated charger only (the fixtures of
      ha-sma-ev-charger, a fake behind `exchange`, real TLS servers on the
      loopback).
- [ ] **Milestone 2 — real charger**: run against a real EVC22 (see "To
      check"), turn the answers (anonymized) into fixtures.
- [ ] **Milestone 3 — more**: the setpoint charging (energy + end time), the
      LED brightness, the standby disconnection (`Parameter.Chrg.StpWhenFl`),
      the manual charging release (`Parameter.Chrg.ChrgApv`, a release is an
      unlock: behind the option, never a switch), the restart of the charger.

## To check on a real charger

- That writing `Parameter.Chrg.ActChaMod` = 4721 stops a charge under way,
  how fast the measurements show it, and whether the charger keeps the mode
  after the vehicle leaves or puts back the mode of the rotary switch (the
  stop's watch would then send it again twice within 90 s).
- That 4718 (boost) starts a charge when a vehicle waits, and which modes
  `possibleValues` offers with and without a Sunny Home Manager.
- The answer of a PUT accepted (204? 200 with a body?) and refused (403 for a
  user without rights?), and of a wrong password on `/api/v1/token` (400
  `invalid_grant`, 401?); whether repeated wrong passwords lock the account
  (the reason of the block without automatic try).
- The lifetime of the token (`expires_in`), and whether a restart of the
  charger invalidates it (401, then a new token once).
- Whether `Parameter.Inverter.AcALim` is kept in flash (a write a minute at
  most is already the rule) and whether a user (not installer) may write it.
- Whether the charger serves its web API over HTTPS only, its certificate
  (self-signed, stable across firmware updates?), and the TLS versions.
- The session states seen in practice (200111-200115, 5169) and whether
  `Measurement.ChaSess.WhIn` keeps the last session until a new one starts.
- Whether the meter reading (`…TotWhIn.ChaSta`) resets at a firmware update.

## Decisions

- **Version 0.1.0 set by hand** in `package.json`, `package-lock.json`, the
  manifest and the `docker_image` tag
  (`ghcr.io/lm1lc3n7/gladys-sma-ev-charger:0.1.0`); the first patch release
  gives 0.1.1. `test/manifest.test.js` checks the four agree. SDK `^0.16.0`
  (the latest published, 2026-10-25: resync with Gladys master, nothing this
  module uses changed).
- **Not in the manifest** (lot rules): `keywords` and `countries` (SMA EV
  Charger is sold in Europe mostly: DE, FR, NL… — to add when the store
  takes them). Categories `vehicles` (an EV charger) and `energy` (it
  matters for the home balance), §3 of the catalog spec.
- **References**: pysmaev 0.1.10 (MIT, alengwenus, commit 131e1eb) and
  ha-sma-ev-charger 1.4.1 (Apache-2.0, alengwenus, commit 0cb1ee1) — licenses
  read in their `LICENSE`: not GPL. Cloned read only in
  `~/code/ref/lot18/`. Ported to JavaScript (`src/sma/client.js`,
  `src/sma/http.js` on `node:tls`), no Python, no runtime dependency but the
  SDK; notices in `THIRD_PARTY_NOTICES.md`, shipped in the image with
  `LICENSE` (the standard Apache-2.0 text, no name). pysmaev's refresh token
  is not used (a new token with the credentials when the one in memory is
  old or refused), nor its writes of other parameters.
- **Neighbour modules** (read only): gladys-alfen (HTTPS charger with a
  pinned certificate, the structure, the command rules, the guard), gladys-
  peblar and gladys-keba (the commands of a charger); the session clock of
  gladys-p1-monitor and gladys-openems; the getConfig() retries of
  gladys-openems; the two clicks of gladys-p1-monitor.
- **Transport**: HTTPS only (the charger serves its web interface over
  HTTPS; ha-sma-ev-charger's plain HTTP option, for a proxy, is not kept).
  Each request is one TLS connection: connect, pin checked (nothing written
  before; the first pin written to `/data` before the password leaves, else
  refused), one request (`Connection: close`), closed. One session at a time
  on the charger (`app.session`): a poll never starts while one is open; a
  command takes the charger from a poll; a stop from anything (the request
  under way fails ABORTED, never applied, never a failure). 8 KB of headers,
  128 KB per answer, chunked bodies, no redirect. `rejectUnauthorized: false`
  only with the pin; TLS 1.2 at least, `DEFAULT@SECLEVEL=1`.
- **Certificate changed**: nothing written, `refusedPin` kept in `/data`, the
  status shows its first 8 bytes; "Trust the new certificate" in two clicks
  (3 to 60 s apart) pins exactly the fingerprint shown. A new address forgets
  the pin, the serial, the last read and a stop kept.
- **Credentials**: user name AND password required (one alone refused, said in
  the status), printable ASCII, 256 characters at most, memory only. The
  access token (memory only) is used until 90 % of `expires_in` (1 min to 24
  h, 1 h without); a 401/403 with an old token gives one new token in the same
  session; with a token just given it is "no right" (status), never a block
  (that read waits 5 min, then doubling up to 1 h). Token request answered
  401, or 400/403 with an OAuth error (`invalid_grant`, `invalid_client`,
  `unauthorized_client`, only `error` read; another 400/403 is an ordinary
  failure, review r1 I4): **block in /data, no automatic try** (stricter than
  gladys-alfen's 15 min / 1 h / 6 h: a charger may lock the account; lot rule
  "refus clair : aucun essai automatique"); lifted by new credentials (tried
  at once) or "Test the connection" (one try a minute, never sooner than the
  interval); a stop clicked during a block logs in at most once a minute after
  the last refusal, and is kept. No hash of the password is kept, so after a
  restart of the container the block stays until one of these.
- **Reads**: token when needed, `measurements/live`, `parameters/search`,
  every interval (30 s by default, 15 s – 1 h). Never sooner than the
  interval (button, Discovery, `connected`, unchanged save, restart: the
  start of the last read kept in `/data` at most once a minute); only the
  reads 5 s and 20 s after a command go sooner (one series at a time). 429:
  pause 1 min – 6 h (Retry-After in seconds, or a date against the `Date`
  header of the same answer; 5 min without), 5xx: a pause of the failure
  delay (1 min at least); both persisted, bounded at a restart, on every
  path but the stop. Failures: 30 s, 1, 2, 5 min, never under the interval.
- **Identity**: one device per serial (`Parameter.Nameplate.SerNum`, lower
  case, 4–40 characters), never per IP. Another serial at the address: the
  old device becomes "not read any more"; a command for it is refused. A
  command refuses a fresh read of another serial; an unreadable serial is
  not another charger (the pin vouches). No serial: not added ("not an SMA
  EV Charger").
- **Features and units** (core `DEVICE_FEATURE_UNITS_BY_CATEGORY`): power,
  current and voltage per phase on `energy-sensor` (W/A/V); the meter reading
  of the charger (`Measurement.Metering.GridMs.TotWhIn.ChaSta`, Wh → kWh)
  **the only index** (`energy-sensor/index`), always through the guard
  (`maxKw` 25, `slackKwh` 0.5) on the session clock; the energy of the
  session on `electrical-vehicle-charge/last-charge-energy-consumption` (kWh,
  never 0: a session counter restarts, the last one stays until the new one
  delivered something); the charge current limit on
  `electrical-vehicle-charge/target-current` (A, read only); status, mode,
  rotary switch and status of the charger as text; charge stopped and error
  on `unknown/binary`. Every role always built. No
  `publishEnergyConsumption`, no daily consumption.
- **States** (`Measurement.Operation.EVeh.ChaStt`): 200111 → AVAILABLE/IDLE,
  plugged 0; 200112 → OCCUPIED, EV_CONNECTED (PAUSED_BY_CHARGER and "charge
  stopped" in the mode "Charge stop"); 200113 → OCCUPIED/CHARGING; 5169
  (locked) → IDLE, connector and plugged unknown; 200115 → FAULTED/IDLE;
  other codes → "Unknown state". Error: fault or status "alarm". Offline:
  status "Charger unreachable", connector UNAVAILABLE, other values kept.
- **Commands**: `stop-charge` and `start-charge` (`button/push`, value 1
  only), `set-mode` (`text/select`: boost, optimized, stop) and
  `set-current` (`text/select` of whole amperes, 6 A to the ceiling); never a
  switch nor a writable binary. The client refuses any other channel or
  value (4720 setpoint included).
- **Stop is protective** (no option, never held back): mode 4721 written in
  its own session, no read before (nothing "already so"), ignores the
  minute, a 429/5xx pause, a failed or hung read (the session under way is
  given up, a TLS handshake under way included), goes before the first read
  after a restart to the serial kept in `/data` (any created device when
  none is kept), and with a `/data` that cannot be written (the first pin
  aside). Not applied (unreachable: new tries 250 ms apart within its 3.5 s;
  a 429 or 5xx answered to the token or to the write; a changed
  certificate; refused credentials): kept in `/data` (`pendingStop`) and sent
  again on its own timer every 30 s (after the Retry-After, 5 min at most),
  whatever the interval, the backoff or a pause of the reads; **never
  dropped by the time** (review r1, B1). It ends only when sent and taken
  (2xx; a silence after the bytes left becomes the watch), when a read shows
  4721, when a start of Gladys is taken by the charger (2xx, 5xx or no
  answer: it may have landed; a start refused, 3xx, 4xx or 429, puts back the stop
  kept, its watch, the last start and the warning of a stop given up as
  they were, review r4 I1), with another charger or address (another
  mode read twice no longer ends it: the stop never applied, nothing was
  started again; a reboot into the rotary switch mode changes the mode too,
  review r2 s15) (review r2, I1: a 4xx of the write no
  longer ends it: 401/403 with a token just given waits for other
  credentials or a successful "Test the connection"; another 4xx is sent
  again every 5 min, given up after 3 identical refusals in a row to the
  resends of one click (a new click of the stop counts from 1 again, review
  r3 m13), said in the status and the badge until a read shows 4721, a new
  stop is sent or kept, or the charger takes a command allowed — a click
  refused before sending, or a command the charger refuses, leaves it,
  review r3 m11, r4). To cancel it: a start or a mode the charger takes
  (the option on; written even when the charger already shows that mode
  while a stop is kept), the mode "Charge stop" set in the SMA app
  until a read shows it, or another address (review r3 m12). With refused
  credentials it is never sent with the same ones: new credentials or a
  successful "Test the connection" send it first; a click of the stop tries
  one login, at most once a minute like the button (review r1, B2). Watch of
  90 s after a stop (kept in `/data`): a poll or follow-up read (never the
  read of a command) showing another mode while no start left since sends it
  again, twice at most — until a read showed it stopped (the read right
  after the write counts: review r1, I2), and afterwards only when a start
  of Gladys may still land (in flight, overtaken, unconfirmed within 90 s,
  kept in `/data`).
- **Start, mode, current** (`allow_commands`, off by default, only `true`
  allows): value validated strictly; the option checked on arrival and in
  `beforeSend` with the generation, the target, the pause, the block, the
  deadline and the ceiling; decided on a read of the same session (start and
  mode: measurements and parameters; current: parameters), never memory; a
  missing value refuses; start refused without a vehicle, on a fault, a lock
  or an unknown state; a mode the charger does not list in `possibleValues`
  refused; nothing sent when already so (unless a guard holds, or a stop is
  kept: a start must leave to end it); the minute
  kept in `/data` BEFORE the first byte (a failed save refuses; given back
  when nothing left or the charger refused). Ceiling: the lowest of
  `max_current` (16 A, 6–32 A), the `max` of `AcALim` and the rated current;
  floor: the `min` of `AcALim`, never under 6 A. A ceiling under 6 A (the
  charger allows less now) refuses the current and the start, never 6 A
  forced (review r1, m3).
- **Outcomes**: sent by 3.5 s or refused unsent ("too slow", "a stop arrived
  meanwhile", "not sent"), answered by 4.3 s. 2xx then a read in the same
  session (400 ms left at least): the value asked → success; the value before
  → "not applied yet" + guard + reads 5 s and 20 s; nothing read → "sent,
  without confirmation". 3xx (never followed) or 4xx on the write → refused
  (the minute given back, a stop kept put back); 429 → pause (same); silence,
  5xx, cut after the bytes left → "sent, without confirmation" + guard +
  reads. The ack never waits for Gladys.
- **Late answers**: a poll read begun before a command left is quarantined;
  a poll given up for a command is dropped; the read of a command is applied
  only when no command left during it; an answer of an old configuration
  (generation) publishes nothing.
- **Freshness**: a reconnection republishes the device, the badge and the
  status, never the old values (the core's cache cleared, the next read sends
  them all); a device created gets the values of a read of the last two
  intervals only. The charger gives no reading time (its channel times are
  the last change): no deduplication on a source time.
- **getConfig()** failing in `connected`: asked again after 5 s, 15 s, 30 s,
  then every minute, without end, the status saying so; the configuration
  read before keeps working meanwhile (the stop goes). Saves in a row are
  applied one after the other (the last one wins); a save cancels a retry.
- **/data**: wall dates on disk, monotonic dates in memory (`src/store.js`),
  bounded when read back (a wait never longer than its maximum, a past date
  never in the future, a stop kept "in the future" dropped). Unreadable is not
  empty: nothing pinned nor sent (the stop included), read again at each
  interval; never written over. Written at a clean shutdown.
- **Hostile answers**: only own fields of plain objects, the known channels
  of `IGULD:SELF` in a `Map`, numbers exact (`''`, a text, `null` are
  unknown, never 0), texts bounded without control characters, at most 1000
  channels and 32 possible values. Logs carry error kinds and HTTP statuses
  only.
- **One charger** per integration in v1 (pysmaev and Home Assistant take one
  host per entry): a scene on several chargers, a target in 5xx not stopping
  the others, do not apply.
- **Review r1 fixes** (2026-10-28): B1, B2, I1, I2 and I4 above; I3: a test
  for each guard the reviewer's mutants left alive (`test/app.test.js`, "Review
  r1, I3"); m1 a TLS handshake under way is closed by a stop, which waits for
  the socket to close; m2 a failed save of the minute says "/data cannot be
  written"; m4 the doubling wait of 401/403 reads; m5 the ack of a kept stop
  never waits for Gladys; m6 a stop that finds the charger unreachable shows
  it offline at once; m7 the index ids of `/data` need a `:` (never
  `__proto__`); m8 `test/kit` is gladys-testkit at commit f8f5301. Equivalent
  mutants: those the reviewer confirmed (r2).
- **Review r2 fixes** (2026-10-28): I1 above; I2 a test for each guard left
  alive (the "already so" under a live guard is NOT equivalent: a command is
  written while a guard of its kind lives, test "under a live guard"); m9 the
  ack of a stop kept for a changed certificate or an unwritable first pin
  says it is kept and when it goes; m10 a block lifted clears the old reason;
  the index guard takes the approved fix of gladys-span-panel (an accepted
  drop is a floor both ways, its margin restarted under the floor).
- **Review r3 fixes** (2026-10-28): I1 a test for each guard left alive (other
  credentials lift the rights of a kept stop; different 4xx never give it up;
  the warning of a stop given up cleared by a read 4721, by a write that
  leaves and by a new stop kept; the button lifts the rights only on a read
  that gave the values, never after a failure nor a 429; a lifted block clears
  the old reason; a value under the accepted floor of the index keeps the
  acceptance; the stop timer armed after the first read of a restart whatever
  it did); m11, m12 (the fields `from`, `changedReads` and `sent` of the kept
  stop are no longer written, older files still read), m13 above. The stop
  timer: armed by every stop kept, again after each try, and by a restart
  after its first read (a command holding the charger then, or a "still
  running" refusal, cannot leave it unarmed); nothing else drops it but
  `halt()`, which a restart follows.
- **Review r4 fixes** (2026-10-29): I1 a start, a mode or a current the
  charger refuses (3xx, 4xx, 429 to its write) changes nothing: what its
  departure ended (`markSent` notes it in `entry.undo`) is put back by
  `restoreRefused` — the stop kept as it was (refusals, wait, timer armed
  again if it fired meanwhile), the watch of a stop, the last start, the
  warning of a stop given up; never for another address. Only a 2xx or a
  lost answer (silence, cut, 5xx: it may have landed) ends a stop. A 3xx on
  a write is a refusal (never followed), as the lot rules say. Tests: s20,
  optimized charging refused 409, the timer fired during a refused start,
  the watch going on, the warning kept, the rhythm kept.
- **Demo files of the template** (`src/devices/*`, `scenes.js`, `widgets.js`,
  `weather.js` and their tests) deleted with `git rm`.
- Logo (2026-12-09): forbidden. https://policy.sma.energy/en/logo-usage: the SMA logo may only be used after actively accepting a licence (non-exclusive, advertising and press purposes, no use giving an impression of a business relationship). Owner SMA Solar Technology AG read there and in https://www.sma.de footer.

## Next patch

- r5 m14 (`src/app.js:2551`): a 5xx on a stop counts as "not applied" while a 5xx on a start counts as
  "applied". Residual case: kept stop, then "Optimized charging" answered 503 and not applied, the charger
  stays in boost. Option: restore the kept stop on a 5xx too (not on a lost answer).
