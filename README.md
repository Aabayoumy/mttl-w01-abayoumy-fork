# MTTL-W01 — per-outlet overcurrent protection fork (abayoumy)

**This repository contains my modifications only.** The upstream firmware project
[`af950833/mttl_w01_standalone`](https://github.com/af950833/mttl_w01_standalone) is **not**
redistributed here. Everything in this repo is either an annotated patch that applies on top of an
upstream release tag, documentation of those changes, a build/flash helper script, or a build of the
resulting tree.

| | |
|---|---|
| original source | <https://github.com/af950833/mttl_w01_standalone> |
| base this series applies to | upstream tag **`v2.1.0`** (commit `2932fb8`) |
| upstream licence | MIT © af950833 — see [`LICENSE`](LICENSE); third-party notices in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |
| affiliation | none — not affiliated with, or endorsed by, LG U+ or the upstream author. Upstream does not support user modifications; questions about these patches belong here |

Device: LG U+ **MTTL-W01** smart multi-tap (four switchable outlets plus always-on USB, a
device-local web UI and optional MQTT/Home Assistant). This fork targets the upstream *standalone*
firmware — the vendor backend removed, the dashboard served by the device itself.

## Features added over the upstream base

What a strip running this fork does that an upstream `v2.1.0` strip does not:

1. **Per-outlet overcurrent protection.** The one current limit judges the total **and** every
   outlet; a per-outlet trip cuts **only** the outlet to blame instead of dropping all four relays.
2. **Trip attribution with an isolated cut.** `channel_mask` names the culprit outlet and `cut_mask`
   decides what is switched off — that outlet for a per-channel cause, all four for aggregate or
   unattributable causes (fail-safe). Over-temperature trips are attributed too.
3. **Trip visibility in Home Assistant.** `sensor.mttl_<short>_protection`: the cut mask as state,
   the latched `reason` as attribute, retained topic, republished after every reconnect.
4. **The per-outlet lock is authoritative.** It used to disable the physical button only; now a
   single gate in the command queue makes every path obey it — buttons, web UI (single and ALL),
   HA/MQTT (single and ALL), auto-off timers and schedules. A refused *manual* command flashes that
   channel's LED three times. Protection always still cuts.
5. **Lock control from Home Assistant.** One switch per outlet, `switch.mttl_<short>_lock1..4`
   (ON = locked), replacing the earlier read-only `sensor.mttl_<short>_lock` (§10).
6. **Timers stay on the device.** The eight auto-off timer entities per strip are no longer
   announced (34 → 26 entities); the timers themselves remain in the web UI, on the buttons and on
   MQTT `…/timerN/set`.
7. **Named, reproducible OTA builds.** `MTTL_OTA_BUILD_ID` replaces the random per-build id, and the
   OTA page accepts a name instead of only 16 hex characters.
8. **Per-outlet current limits, stored once.** The payload keeps the four `channel_current_ma`
   values; on 2.1.0 they live in the new append journal, and a record left by 2.0.x firmware is
   imported once on the first boot of this build instead of being lost (§6).
9. **Arabic power pages, English Settings.** Egyptian Arabic for the device, protection, scheduler
   and timer pages, English for Wi-Fi, MQTT, Firmware and Logs (§7). The language is a setting on the
   device, so every browser agrees, numbers stay Western and readings stay LTR.
10. **One Settings tab.** Wi-Fi, MQTT, Firmware and Logs sit behind a single *Settings* nav button
    with a chip row, leaving the four everyday pages as top-level tabs (§8); hashes, the OTA panel
    and the rest of the controller are untouched.
11. **Per-outlet restart.** Each card's action row is split in half: the on/off switch on one side and
    *Restart* on the other. Restart switches that outlet off, counts five seconds down on the button,
    then switches it back on — a power cycle for a router, a monitor or anything wedged, without
    walking to the strip. It only appears on an outlet that is on and unlocked (so `PVE1` can never
    be cycled by accident), and is disabled while another command is in flight or the device is not
    ready (§9).
12. **Long-press a channel button to toggle its lock.** Hold any numbered outlet button for ≥ 5 s to
    lock or unlock it. A locked outlet's LED flashes three times to confirm. Protection still cuts a
    locked outlet; every software command (web, MQTT, timer, schedule) is refused.
13. **Idle auto-off per channel.** An optional per-outlet auto-off timer: when enabled, the firmware
    monitors the outlet's power draw and turns it off if it stays below a configurable threshold for a
    configurable wait period. Threshold and wait time are shared across enabled outlets; each outlet is
    opted in individually via the new *Auto-off* tab. Settings record bumped to v9 (three new fields:
    `auto_off_mask`, `auto_off_threshold_mw`, `auto_off_minutes`). A locked outlet cannot carry an
    auto-off timer; both are validated and the lock is authoritative. Default: all outlets off, 2 W
    threshold, 10 min wait.
14. **Green card tint when on.** Each outlet card gains a green double-edge border when the outlet is
    on, providing an at-a-glance active/inactive state across all four outlets without any reading.
15. **Device name in the page header.** The `<h1>MTTL-W01</h1>` header updates from `render()` to
    show the device's configured name from the settings record, falling back to `MTTL-W01` before the
    first API response arrives.
16. **Reset kWh button.** A *Reset kWh* (`صفّر kWh`) button appears on the controls row alongside
    *All ON* / *All OFF*. It POSTs to `/api/energy`; the firmware sets a flag in the worker loop and
    calls `mttl_sdk_energy_reset()` to zero all energy counters atomically from the worker thread.
17. **Outlets come back on after a power cut, locked ones included.** The latching relays come back
    *released* after mains loss while flash still records them as on, and a locked outlet then
    stayed dark because every command path refused it. Once per boot the firmware re-drives every
    outlet saved as on (§10).

All of this is RAM-budget work: the firmware text shares its region with the gzipped web UI, and the
linker refuses an image that crosses the reserved stack budget. The auto-off feature added ~575 B of
C text and ~761 B of UI gzip, requiring the MSP reserve to be reduced from 4096 B to 3072 B
(`__mttl_msp_limit` raised from `0x1006F000` to `0x1006F400`). Features #15 and #16 added a further
~292 B of C text and ~108 B of UI gzip. The published build (20,051 of the 20,200 B UI cap) leaves a
**112 B** static gap to the MSP limit. Feature #17 and the HA lock switches cost ~84 B of C text
(no UI change). The `abayoumy-lock-ha` build leaves **36 B**. Per-object costs, the build log and every
measurement are in [`docs/FEATURE-per-channel-current.md`](docs/FEATURE-per-channel-current.md).

### Upstream vs this fork, side by side

| behaviour | upstream `v2.1.0` | this fork |
|---|---|---|
| over-current judgement | the aggregate total only | the total **and** each of the four outlets, from the same limit |
| a per-outlet trip | impossible — any trip cuts all four relays | cuts **only** the blamed outlet |
| over-temperature trip | unattributed → cuts all four | attributed to the channel → cuts that outlet only |
| aggregate current / power, or an unattributable cause | cuts all four | unchanged — fails safe to all four (`MTTL_PROTECTION_CUT_ALL` = `0x0f`) |
| automatic re-enable after a trip | none | none (upstream semantics kept) |
| trip visibility | device web UI only | `sensor.mttl_<short>_protection` (index 25) |
| padlock meaning | disables the **physical button** only (`control_enqueue` filtered its mask by `local==2`) | **every** command path is refused |
| lock feedback | a locked button press flashes that LED | any refused *manual* command flashes that LED 3×; timer and schedule refusals stay silent |
| lock in HA | none | four switches `switch.mttl_<short>_lock1..4` (indices 26–29), lock and unlock |
| after a mains power cut | relays assumed to have held; only the LEDs are restored | every outlet saved as on is re-driven on once at boot, lock included |
| locked outlet + an auto-off timer | allowed (the timer switched the outlet) | refused when saving, and normalised away when an older record is loaded |
| schedules that target a locked outlet | fire | kept as data, cannot fire while locked, work again after unlocking |
| timers announced to HA | 8 entities + retained state topics per strip | none — a device feature only |
| entities announced per strip | 34 | **30** (34 → 26 with the timers removed, +4 lock switches) |
| OTA build id | random `secrets.token_hex(8)`; the OTA page accepted `/^[0-9a-f]{16}$/` only | `MTTL_OTA_BUILD_ID` used verbatim; the page accepts `/^[0-9a-z][0-9a-z._-]{3,31}$/` |
| protection-tab footer | *"No automatic ON or lock. Sensor failures show errors only. This does not replace hardware safety protection."* | removed — protection is implemented; the two-round policy hint above the form stays |
| settings record | v7 in two 4 KiB sectors | **v9 payload** (v7 + 4 × `u16 channel_current_ma` + `u8 auto_off_mask` + `u16 auto_off_threshold_mw` + `u16 auto_off_minutes`) in 2.1.0's 128-record append journal; the two 2.0.x sectors are imported once, then erased |
| dashboard language | Korean and English, switched by a header button and remembered in `localStorage` and in the settings record | **Arabic or English**, chosen on the device and read back from the settings record: Egyptian Arabic for the device/protection/scheduler/timer pages, **English for the Settings group** (Wi-Fi, MQTT, Firmware, Logs) |
| idle outlet auto-off | none | configurable per outlet — threshold (mW) and wait (minutes) shared; enabled per outlet; a locked outlet cannot have an auto-off timer |
| channel lock toggle | physical button only, always enabled | physical button short press **and** ≥ 5 s long-press to toggle lock |

### 1. Protection — one limit, per-outlet judgement, isolated cut

* **One limit covers everything.** The existing `protection.current` field in the device web UI
  (1000–16000 mA, floor 1000 mA) judges the total **and** each outlet. There is no separate
  per-outlet setting, no per-outlet UI and no extra enable bit: enabling the overcurrent limit
  (`0x02`) enables both judgements.
* **Confirmation is unchanged:** two consecutive over-limit rounds. A per-channel verdict is only
  possible on a round that actually read all four channels, so a half-populated round can never
  produce one.
* **What gets cut:**

  | cause | relays cut |
  |---|---|
  | per-channel current, one outlet | **that outlet only** |
  | per-channel temperature, one outlet | **that outlet only** |
  | aggregate current | all four |
  | aggregate power | all four |
  | per-channel **and** aggregate in the same round | the attributed outlet(s) only — with one limit for both judgements, an outlet over the limit also takes the total over it in the same round, so this is one event, not two |
  | unattributable / unknown | all four (fail-safe) |

* `reason` keeps its original bit meaning (1 temperature / 2 current / 4 power) so the web UI, MQTT
  and `/api/status` readers keep working. `channel_mask` says *which* outlet caused a trip;
  `cut_mask` says which relays to switch off.
* **No automatic re-enable** after a trip — upstream semantics (priority ALL-OFF command, no
  persistent latch) are preserved.
* **Settings:** the v8 record carries four `channel_current_ma` values. The firmware judges each
  channel against `current_ma` and never reads the array, and the web UI mirrors the single limit
  into all four on save — so the stored record stays self-consistent, `/api/config` keeps reporting
  `channel_current` for older readers, and a downgrade to a pre-fork build reads the mirrored
  values as its per-outlet limits.

### 2. Trip visibility in Home Assistant (`patches/0002-…`)

| | |
|---|---|
| entity | `sensor.mttl_<short>_protection` — "… Protection", `entity_category: diagnostic` |
| index | `MTTL_HA_TRIP_INDEX` = **25** (the table holds 27 entries) |
| state | cut mask of the outlets that are **still off**: bit 0 = outlet 1 … bit 3 = outlet 4; `0` = nothing cut |
| attribute | `reason` — cause of the last trip, latched: 1 temperature / 2 current / 4 power |
| topic | `<base>/protection`, **retained** (a cut is a state, not a sample that can go stale) |
| payload | `{"mask":N,"reason":R}`; discovery uses `val_tpl: {{ value_json.mask }}` with `json_attr_t` on the same topic |
| published | on change of mask or cause, plus once after every (re)connect — it rides the existing 500 ms sensor rotation, so a cut reaches HA in about a second |

Design points that matter for automations:

* The mask counts only the outlets the last trip cut that are **still off**. Restoring power returns
  it to `0`, which re-arms the entity — so a repeat trip notifies again. A latched "tripped" flag
  would notify once in the device's lifetime and never again.
* Outlet names are deliberately not in the payload: names are free-form strings up to 64 bytes (two
  outlets on my strip are both named `SBar`). Names are resolved on the HA side from the switch
  entities, so renaming an outlet keeps any template correct.
* `reason` is latched from the last trip — ignore it whenever the state is `0`.
* A ready-to-paste notification automation is in
  [`docs/HA-LIMITS-WIRING.md`](docs/HA-LIMITS-WIRING.md) (verified for all mask × cause
  combinations). It is **not** installed in my HA config, so nothing notifies by itself.

### 3. The per-outlet lock is authoritative (`patches/0006-…`)

**What was wrong upstream.** `control_enqueue()` — the single queue every command goes through —
filtered its channel mask by `local==2`:

```c
mask = local==2 ? (15u & ~device.settings.button_lock) : 15u;
```

`local` is the command's origin: 2 = physical buttons, 0 = web UI and HA/MQTT, 1 = the auto-off
timers and the schedules. So only a button press (or the ALL button) consulted the padlock — the
web-UI toggle, the HA switch, an HA "all on/off", a timer expiry and a schedule rule all switched a
locked outlet anyway. Protection was already outside the queue and unaffected.

**Now** the mask is unconditional (`15u & ~button_lock` for every origin), and the resulting state
is visible and consistent:

* A locked outlet is refused on **every** path. An ALL command (channel 4) then applies to the
  unlocked outlets only, and a fully locked strip refuses every command.
* A refused **manual** command (web UI, HA/MQTT — `local==0`) flashes that channel's LED three
  times — the same feedback a locked button press already gave. Refusals coming from a timer or a
  schedule stay silent: they retry on every worker pass and would blink forever.
* **A locked outlet cannot carry an auto-off timer**, because the timer is itself a command path:
  `mttl_settings_valid` refuses such a record, and `mttl_settings_unpack` clears a timer found
  behind a lock bit — so a record written by the previous firmware still loads instead of being
  rejected.
* **Schedules stay data.** A rule that targets a locked outlet is neither refused nor deleted: it
  simply cannot fire while the lock is set, and works again after unlocking. Refusing it at save
  time would force deleting and re-creating rules around every lock.
* **Protection is never blocked.** Protection does not go through the command queue, so a trip cuts
  a locked outlet exactly as it cuts an unlocked one.
* The web UI follows: the padlock tooltip says what the lock really does, a locked outlet's toggle
  is disabled, the timer editor treats a locked channel like a schedule conflict (*"Locked outlet.
  Unlock it before registering a timer."*, inputs disabled, value forced to 0), and the scheduler
  hint notes that a schedule does not switch a locked outlet either.

| lock in Home Assistant (patch `0020`) | |
|---|---|
| entities | `switch.mttl_<short>_lock1` … `lock4`, named "<outlet name> Lock"; ON = locked |
| indices | `MTTL_HA_LOCK_INDEX` = **26** … 29, after the trip sensor |
| command | `<base>/5/set` … `<base>/8/set` (outlet 1…4), `ON` / `OFF`, not retained |
| state | the retained `<base>/lock` topic, payload `{"mask":N}`; each switch reads its own bit with `{{ 'ON' if value_json.mask//<bit>%2 else 'OFF' }}` |
| published | on change, plus once after every (re)connect (the app struct starts at `0xff`) |

Before patch `0020` the lock was a read-only `sensor.mttl_<short>_lock` (patch `0006`), with payload
`{"mask":N,"locked":"1,3"}`.

Behaviour notes:

* **Refused commands need no special handling in HA**: the switches are announced with
  `optimistic: false`, so Home Assistant reverts the entity to the device's real state on its own.
  The command topics are not retained, so nothing is replayed when the outlet is unlocked.
* A lock change from HA takes the same one-shot flash save as the long-press (both go through
  `timer_config_request()` with `MTTL_LOCK_REQUEST`). The outlet LED flashes to confirm. **Locking
  also clears that outlet's auto-off timer and idle auto-off**, which a locked outlet cannot carry.
  Before `0020`, a long-press lock was silently refused when the outlet had a timer.
* Unlocking restores full control immediately: no reboot, nothing queued.
* A locked outlet that is *off* (e.g. after a protection cut) stays off until it is unlocked: from
  HA, the web UI or the button.
* **Upgrading from a 27-entity build**: clear the retained `homeassistant/sensor/mttl_<short>_lock/config`
  first, or HA keeps a stale lock sensor. **Downgrading**: clear
  `homeassistant/switch/mttl_<short>_lock1..4/config`.

### 4. Timers are a device feature, not HA entities (`patches/0005-…`)

Deleting the timer entities in HA alone never sticks — the strip re-announces all eight after every
reconnect — so the announcement is gone from the firmware: the `index>=25` / `index>=29` discovery
branches are deleted and the two state publications that existed only to feed them (`…/timerN`,
`…/timer_remainingN`) are gone with the fields behind them. `MTTL_HA_ENTITIES` went 34 → 26 and the
trip sensor became the last index.

What deliberately stays: the timers themselves — the local timer logic, the device web UI, the
buttons and the MQTT `…/timerN/set` command path. They are simply no longer *announced* to Home
Assistant. The host test asserts the whole table: 26 entries, no `number` component anywhere, no
topic containing `timer`, and a refusal at `MTTL_HA_ENTITIES` and beyond.

### 5. Named, reproducible OTA builds (`patches/0004-…`)

`MTTL_OTA_BUILD_ID=<name>` is used verbatim wherever the build id appears, in place of the random
`secrets.token_hex(8)` (leaving it unset keeps the old behaviour). The OTA page's build-id guard was
relaxed from `/^[0-9a-f]{16}$/` to `/^[0-9a-z][0-9a-z._-]{3,31}$/`, so a named build still appears
as *Current build* and still drives the "Build verification: OK / NOT MATCHED" line after an upload.
`/api/firmware/status` reports the name as-is. Named ids are what make these builds
byte-reproducible: two builds of the same tree produce the same sha256.

The same commit removed the protection tab's closing note (*"No automatic ON or lock. Sensor
failures show errors only. This does not replace hardware safety protection."* and its Korean
counterpart): local protection is implemented, so the sentence was misleading. The hint above the
form — the two-round policy, the mask/reason semantics and the ~10 s channel sampling — stays.

### 6. Settings storage: v8 payload in the 2.1.0 journal (`patches/0009-…`)

The payload is still v8 = v7 + 4 × `u16 channel_current_ma`: tail 66 → 74, `needed` 82 → 90, packed
record 118 B, and a v4–v7 record **migrates with 16,000 mA defaults** instead of being rejected. The
fork keeps the record self-consistent: it never reads the array when deciding, and the web UI mirrors
the single limit into all four values on save, so the stored record, `/api/config` and a downgraded
firmware all agree.

Upstream 2.1.0 replaced the two 4 KiB settings sectors with a 128-record append journal (1 KiB
records, CRC32 + sequence, two 64 KiB banks at `0x70000` and `0xE0000`). Upstream deliberately does
not migrate the 2.0.x record, so a first 2.1.0 boot would fall back to defaults — Wi-Fi, MQTT, names,
limits, lock, timers, schedule, language and energy lost, and the strip back on its setup AP.
`0009` reads the newer of the two legacy slots (`0xEE000`/`0xEF000`), writes it through the journal
writer's own read-back path, and erases both legacy sectors so the import runs at most once and can
never resurrect stale settings. On hardware it took the LivingRoom strip from 2.0.17 to 2.1.0 with
all 28 configuration fields intact (see *Verification*).

### 7. Two languages: Arabic power pages, English Settings (`patches/0008-…`, `0010-…`)

The strip is used in Egyptian Arabic at home, so the four everyday pages are translated — but the
technical pages stay in English, where their labels match the vendor tools, the MQTT topics and the
documentation.

| | |
|---|---|
| where the choice lives | the `language` byte of the settings record (`/api/config`), written from any browser; **not** `localStorage`, so a phone, a laptop and a kiosk all show the same language |
| Arabic pages | device (`المشترك`), protection (`الحماية`), scheduler (`الجدولة`), timer (`التايمر`) — headings, labels, hints, unit words, both editors, the event log and the header button (`العربية` ⇄ `English`) |
| English pages | the whole Settings group — Wi-Fi setup, HA · MQTT, Firmware, Logs, chip row included — in both languages: those keys carry no Arabic value in `ui/i18n.js`, so they fall back to the English table, and where a key is shared with an Arabic page (`netState`, `apiUnavailable`, `saveDevice`) the panels resolve it in English explicitly |
| layout | `dir` is set on the document root; the Settings group is laid out LTR so English is not mirrored, while readings, IPs, MACs, hashes and the `UTC±hh:mm` offset stay LTR inside the RTL pages via `unicode-bidi:isolate` |
| text style | Egyptian colloquial with the technical terms transliterated (المشترك، الحماية، الجدولة، التايمر، واي فاي، الفيرموير) and Western digits — `81.760 W`, `4.834 kWh`, `219.3 V` |
| build guards | every Arabic value must contain Arabic script, every Arabic key must exist in the English table, and no Settings key may be translated; the gzipped dashboards are still checked against the 20,000 B cap |
| RAM | the Arabic pages are 2,696 B of gzip (16,039 → 18,735); the restart button adds 445 B (→ 19,180) and the refresh landing tab 2 B (→ 19,182), which took the link gap from 4,148 B to 1,036 B |

The Korean dictionary and the inline `ko`/`en` pairs stay deleted (`0007`): the Arabic pages use the
same single-table mechanism, so `text(language,key,args)` returns English for any key without a
translation. Protection, the lock, the timers, the schedules and the HA entity list are untouched —
27 entities per strip before and after.

### 8. One Settings tab (`patches/0010-…`)

Wi-Fi setup, HA · MQTT, Firmware and Logs were four of the eight top-level tabs. They are now one
*Settings* (`الإعدادات`) tab with a chip row (`#subnav`), so the four everyday pages are the only
top-level tabs. The section ids (`#wifi`, `#mqtt`, `#firmware`, `#logs`) did not change: deep links,
the OTA panel replacement and the live controller keep working, and the chip row follows the hash,
the back button and the tab state.

The page also had to *choose* a tab on load. It did that once, after the first successful
`/api/status`, and any state other than *Connected* meant "needs Wi-Fi": refreshing while the strip
was still Connecting (3) or Obtaining IP (4) — normal right after a reboot, an OTA or a Wi-Fi hiccup
— opened Wi-Fi and stayed there after the strip connected. `patches/0013` makes the power strip the
default and picks Wi-Fi only in Setup AP (2); `#wifi`, `#mqtt`, `#firmware` and `#logs` still win,
and the one-second Settings flash while the first poll was in flight is gone.

### 9. Per-outlet restart (`patches/0011-…`, `0012-…`)

A power cycle is the usual fix for a wedged router, camera or monitor, and before this patch it meant
switching the outlet off and remembering to switch it back on. Each outlet card now has two buttons in
its action row: the on/off switch (half width) and **Restart** (`ريستارت` on the Arabic page).

| | |
|---|---|
| sequence | off → wait for the relay to confirm *off* → five-second countdown on the button → on, with three attempts to restore power |
| if off fails | the outlet is checked; if it is verifiably still *on* nothing happens and one log line says so |
| if on fails | logged, and the card keeps showing the confirmed *off* state so the load is never silently left dead |
| shown when | the outlet is on and unlocked; hidden otherwise (the on/off switch then stretches to the full row) and visible again during the countdown, when the outlet is deliberately off |
| disabled when | another command is pending, or the device is not ready (state ≠ normal, hardware not ready) |
| during the cycle | the countdown is printed on the Restart button and both buttons are disabled |
| where it runs | browser-side (`ui/live.js`) over the existing `/api/control` — no firmware change, no new endpoint, no timer in flash. Closing the tab during the five seconds leaves the outlet off; that is the one caveat, and it is why the countdown is on the button |
| log | English, like the rest of the Logs panel: `Outlet 1: restarting (off for 5 s)`, and on failure `Outlet 1: restart could not switch it back on` |

### 10. Power-on restore (patch `0020`)

The relays are latching, and the firmware used to restore only the LEDs at boot
(*"Restore indicators without pulsing latching relay coils"*). In practice the relays come back
**released** after a mains cut, while flash still records them as on. A locked outlet then stayed off
with no way back except unlocking it, which matters for an outlet that feeds a server.

Now, on the worker's first pass (before any web, MQTT or button command can arrive), every outlet
saved as on gets one priority ON command through `relay_force(mask, 1)`. This is the old
`protection_off()` generalised to on/off; the protection cut is now `relay_force(cut_mask ?: 15, 0)`
with unchanged behaviour. The restore bypasses the lock on purpose: it restores the locked state
rather than commanding against it. Pulsing the set coil of a relay that already holds doesn't
interrupt power, so an OTA reboot stays harmless. Outlets saved as off, including those a protection
trip cut, are left alone.

### Not built: Home Assistant control of the limits — measured, does not fit

Four MQTT `number` entities (read *and* write the limits from HA) were implemented and measured: the
discovery-and-command version costs ≈1,004 B against the ≈660 B gap that existed at the time, which
pushes `__HeapLimit` past the reserved MSP budget — the linker rejects the image outright
(`ld: application overlaps reserved MSP budget`). The work is kept as
[`patches/wip-0002-ha-limit-entities-does-not-fit.patch`](patches/wip-0002-ha-limit-entities-does-not-fit.patch)
on branch `wip/ha-limit-entities`. The numbers, the alternatives and the zero-firmware-cost REST
sensor variant are in [`docs/HA-LIMITS-WIRING.md`](docs/HA-LIMITS-WIRING.md). The decision: keep
limit *changes* in the device web UI (which shows the temperature, current and power limits together)
and spend the RAM on what HA is genuinely good at — knowing that something was cut, and knowing what
is locked.

### Deliberately unchanged from upstream

No automatic re-enable after a trip; fail-safe all-four cut for unattributable causes; the aggregate
power limit is untouched (a per-channel *power* limit would be the same judgement as per-channel
current at a fixed voltage, for double the storage, code and UI); timers only run while their outlet
is on; HTTP and MQTT are unauthenticated on the LAN, so the strip belongs on a trusted VLAN/SSID.

## Patches

Eighteen commits on top of upstream `v2.1.0`. `.patch` is `git format-patch` output (apply with `git am`),
`.diff` is the same commit as a plain diff for reading.

| patch | commit | feature |
|---|---|---|
| `0001-per-channel-current-isolation` | `c678dac` | per-outlet current limits; a trip cuts only the blamed outlet (§1) |
| `0002-protection-trip-visibility` | `7229d41` | the HA protection sensor, index 25 (§2) |
| `0003-current-limit-every-outlet` | `9771e87` | one limit applies to every outlet, not one (§1) |
| `0004-ui-note-and-build-id` | `f2a47bc` | protection note off, named OTA build ids (§5) |
| `0005-timers-are-not-ha-entities` | `6bc9f85` | timers stop being HA entities, 34 → 26 (§4) |
| `0006-lock-every-command-path` | `c95df42` | the lock gates every command path; HA lock sensor, 26 → 27 (§3) |
| `0007-english-only-dashboard` | `8b5ee54` | English-only dashboard; Korean dictionary, inline `ko`/`en` pairs and the language selector removed (§7) |
| `0008-arabic-main-page-device-language` | `f4b4d05` | Egyptian Arabic for the main page; language stored in the settings record (§7) |
| `0009-settings-import-legacy-record` | `98d6fae` | one-time import of the 2.0.x settings record into the 2.1.0 journal (§6) |
| `0010-settings-tab-arabic-pages` | `ce49d0c` | the Settings tab and chip row; Arabic for the power pages, English and LTR for the Settings group (§7, §8) |
| `0011-restart-button` | `adae332` | half-width on/off switch plus a per-outlet Restart (off, 5 s, on), disabled when off or locked (§9) |
| `0012-restart-hidden-when-off-or-locked` | `b21aaa5` | hide the Restart button unless the outlet is on and unlocked; it stays visible during the countdown (§9) |
| `0013-default-tab-power-strip` | `4f166a1` | open on the power strip after a refresh; Settings > Wi-Fi only in Setup AP, not during Connecting/Fault (§8) |
| `0016-card-green-when-on` | `e36ff04` | green card background (white text) when outlet is on |
| `0017-card-green-edge-when-on` | `df12290` | revert full green background; keep green double-edge border only (§14) |
| `0018-idle-autooff-channel-lock` | `a2511fa` | idle auto-off per channel; long-press channel button ≥ 5 s to toggle lock (§13) |
| `0019-hostname-header-reset-kwh` | `98435e7` | device name in page header; Reset kWh button on controls row (§15, §16) |
| `0020-ha-lock-switches-boot-restore` | `1456828` | HA lock switch per outlet (sensor → 4 switches, 27 → 30); re-drive saved-on outlets at boot (§3, §10) |

`patches/README.md` documents each patch; `patches/2.0.15/` holds the earlier series based on the
older 2.0.15 base (superseded, kept for reference).

## Layout

| path | contents |
|---|---|
| `patches/` | the fork's commit series for upstream `v2.1.0` — see the table above |
| `docs/` | `FEATURE-per-channel-current.md` — the full write-up (design, measurements, every on-hardware verification run); `HA-LIMITS-WIRING.md` — the Home Assistant entity contract, template recipes, RAM options; `REVIEW-per-channel-protection.md` — design review; `BUILD_LXC.md` — the build environment. Paths quoted inside these documents are relative to this repository's root |
| `tools/` | build/verify helpers (`measure-build.py`, `fwr-compare.py`, `fwr-asset-compare.py`, `sdk-overlays.py`, `ui-asset-report.py`, `strip-snapshot.sh`, `strip-config-write.py`) — see `tools/README.md` |
| `firmware/` | the latest compiled firmware, its manifest and `SHA256SUMS` |
| `ha/` | Home Assistant dashboard outlet card (lock badge, long-press lock/unlock, names from the strip) — see [`ha/README.md`](ha/README.md) |
| `LICENSE`, `THIRD_PARTY_NOTICES.md` | upstream MIT notice; third-party component notices carried over from upstream |

## Apply, build, flash

```sh
# 1. get the original source at the base tag
git clone https://github.com/af950833/mttl_w01_standalone.git
cd mttl_w01_standalone && git checkout v2.1.0

# 2. apply this series (resulting tree: 0f164b82db2da9dc264e043724ab38b21d051152)
git am /path/to/mttl-w01-abayoumy-fork/patches/00*.patch

# 3. host unit tests (no hardware needed) — expect 305 + 31 checks, 0 failed
sh source/standalone/host_test/run.sh
cd source/standalone && for t in tests/*.cjs; do node "$t"; done   # 4 node tests

# 4. build (needs the upstream builder and the vendor toolchain; see tools/README.md)
export MTTL_GCC_DIR=$HOME/mttl-tools/gcc
export MTTL_TERSER_ROOT=$HOME/mttl-tools/js/node_modules/terser
export MTTL_OTA_BUILD_ID=abayoumy-en-ar      # named id -> byte-reproducible build
~/mttl-tools/venv/bin/python3 source/build.py
```

Flash over the air on the local network (the strip swaps boot slots and reboots; the upload takes
~20–30 s and it answers again ~20–40 s later):

```sh
curl -X POST http://<strip-ip>/api/firmware/upload \
  -H "Content-Type: application/x-mttl-fwr" -H "Origin: http://<strip-ip>" -H "Expect:" \
  --max-time 150 --data-binary @firmware/mttl-w01-2.1.0-abayoumy-autooff.fwr
curl -s http://<strip-ip>/api/firmware/status   # expect build_id abayoumy-autooff, version 2.1.0
```

## The build in `firmware/`

### Latest: `abayoumy-lock-ha` (patch 0020), running on both strips

| | |
|---|---|
| file | `mttl-w01-2.1.0-abayoumy-lock-ha.fwr` |
| size | 335,960 bytes |
| sha256 | `51bb40ff0c4786fd1f62b1433d59eea96480c0ea1a979ff8419473e18e6a9aa2` |
| build id / version | `abayoumy-lock-ha` / `2.1.0` (base `v2.1.0`) |
| RAM gap to MSP | 36 bytes free |
| UI assets | unchanged from `abayoumy-autooff` (20,051 bytes gzip) |

Built twice with the same sha256. Host tests pass. Flashed on 2026-12-26: the BedRoom strip first, where
`PVE1` stayed on and locked through the OTA reboot, then the LivingRoom strip. Settings were identical
before and after on both. HA lock/unlock was tested from HA. The new HA entities had no unavailable states.

### Previous: `abayoumy-autooff` (patch 0019), rollback image

| | |
|---|---|
| file | `mttl-w01-2.1.0-abayoumy-autooff.fwr` |
| size | 335,880 bytes |
| sha256 | `ee0315cf9287664f7f9a8e5d2ad22a21a55dc6bad405c4fc77d468e81e8f8a90` |
| build id / version | `abayoumy-autooff` / `2.1.0` (base `v2.1.0`) |
| profile | `NETWORK_OTA_TEST_RAM_SETTINGS` (relay, OTA write, settings flash and one-time legacy import, watchdog enabled) |
| RAM gap to MSP | 112 bytes free (3,072-byte stack reserve; `__mttl_msp_limit` raised to `0x1006F400`) |
| UI assets | 3 assets, 20,051 bytes gzip total (cap 20,200) — English + Arabic + restart + auto-off tab + device name header + Reset kWh |

Only the latest build is published. The earlier ids (`abayoumy`, `abayoumy-notimers`, `abayoumy-lock`,
`abayoumy-en`, `abayoumy-en-ar`) were intermediate steps; their logs and manifests are not in this repo.
Rebuilding `abayoumy-autooff` from the patch series gives the same sha256 twice in a row. It was flashed to both
strips on 2026-11-01 — the LivingRoom strip (then `10.0.0.53`) first, then the BedRoom strip (then `10.0.0.54`),
whose `PVE1` outlet feeds the Proxmox host and held through both OTA reboots.


## Home Assistant

With MQTT discovery, a strip running `abayoumy-lock-ha` announces **30 entities**: the four switches
plus an ALL switch, voltage/current/power/energy per outlet and totals, the protection sensor
`…_protection` (trip state: `channel_mask` as state, latched `reason` as attribute), and the four lock
switches `…_lock1..4` (§3). `abayoumy-autooff` announces 27: the same, with a read-only `…_lock`
sensor instead of the switches. Entity contract, topics, payloads and template
recipes: [`docs/HA-LIMITS-WIRING.md`](docs/HA-LIMITS-WIRING.md).

### Dashboard card

[`ha/`](ha/README.md) has a ready-made [button-card](https://github.com/custom-cards/button-card) template.
Each outlet card shows the outlet name read from the strip, On/Off with a padlock and "· Locked". Tap
switches the outlet, long-press locks or unlocks it (with a confirmation), and double-tap opens more-info. To
use it:

1. Install button-card from HACS (Frontend).
2. Paste `ha/mttl-outlet-card.yaml` into the dashboard's raw configuration.
3. Add the cards from `ha/example-cards.yaml`, with your strip id in place of `XXXXXXX`.

Timers are intentionally not announced (§4). MQTT is needed for Home Assistant visibility and
control only — protection, timers, schedules and the lock all work on the device without a broker.

## Verification

The builds that were flashed were checked on physical strips before being published: OTA slot swap,
`/api/config` unchanged across the reboot, preserved energy counters, UI assets matching the
manifest, every announced entity present in HA, and behavioural tests of the trip isolation, the lock
(buttons, web UI single/ALL, HA single/ALL, timers, schedules) and the timer rule. The host unit suite
passes **275 checks / 0 failed**; applying the
published patches (0001–0013, 0016–0019) to a pristine upstream `v2.1.0` reproduces the tree
the firmware here was built from.

Both strips now run `abayoumy-autooff` on 2.1.0 (flashed 2026-11-01):

| | LivingRoom `10.0.0.53` | BedRoom `10.0.0.54` |
|---|---|---|
| build id | `abayoumy-autooff` | `abayoumy-autooff` |
| `/api/config` | all settings survived the flash; new v9 fields (`auto_off_mask:0, auto_off_threshold_mw:2000, auto_off_minutes:10`) added | same; `button_lock:1` (PVE1 locked), PVE1 confirmed on through both OTA reboots |
| language | 1 (English) | 1 (English) |
| HA | 27 entities, 0 unavailable | 27 entities, 0 unavailable |

Arabic mode was also rendered headlessly against a stubbed device API: the device page shows
`81.760 W`, `4.834 kWh`, `219.3 V` with Arabic labels and Western digits, the protection, scheduler
and timer pages are Arabic, and all four Settings panels — chip row included — are English and LTR.

The restart button was verified the same way, then end-to-end on the BedRoom strip: the browser sent
`/api/control` *off* and, five seconds later, *on*; the Monitor outlet came back on power and the log
read `Outlet 1: restarting (off for 5 s)`. On the stubbed API, the countdown ran `5 → 1` while the
switch was disabled; on the same grid the button was hidden for the off outlet, for both locked
outlets and shown only on the on/unlocked card, whose neighbour's pending command left it disabled. The language record was checked across two OTA reboots (2 stayed 2) —
the earlier drift to English came from a stale full-record save in a browser tab, not from the
journal.

The hostname header and Reset kWh button were verified on the stubbed API: the `<h1>` updates to the
device name from `configuration.name` on the first successful status poll and falls back to
`MTTL-W01` before the API responds; the Reset kWh button fires `POST /api/energy`, is disabled
while the device is not ready (state ≠ 5), and the firmware's worker loop calls
`mttl_sdk_energy_reset()` atomically when all guards clear. Raw transcripts and photos are not
included in this repository.

## Licence

The patches and documentation here are my modifications of MIT-licensed upstream work and are
released under the same terms — [`LICENSE`](LICENSE), with the copyright notice © 2026 af950833
retained. Third-party components (SDK, compiler, runtime) are **not** relicensed by this repository:
the compiled firmware contains them and their own terms continue to apply — see
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
