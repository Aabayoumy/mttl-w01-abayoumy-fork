# Home Assistant outlet card

A dashboard card for each outlet of a strip running `abayoumy-lock-ha` (patch 0020). It shows:

- the **outlet name from the strip**, so renaming an outlet in the strip's web page renames the card;
- **On / Off**, plus **· Locked** and an amber padlock when the outlet is locked (a faint open padlock when it isn't);
- the card greyed out with "Unavailable" when the strip is offline.

| gesture | action |
|---|---|
| tap | switch the outlet on/off (a locked outlet refuses; its LED flashes and the card goes back) |
| long-press | lock / unlock the outlet, after a confirmation |
| double-tap | more-info dialog |

No custom integration is needed. The strip announces its entities over MQTT discovery. The card uses
`switch.mttl_<id>_sw1..4`, `switch.mttl_<id>_lock1..4` and `switch.mttl_<id>_all`.

## Files

| file | what |
|---|---|
| [`mttl-outlet-card.yaml`](mttl-outlet-card.yaml) | the `button_card_templates` block: `hc_tile` (base tile) and `hc_outlet` (outlet card) |
| [`example-cards.yaml`](example-cards.yaml) | a grid of four outlet cards for one strip |

## Install

1. **Prerequisites**
   - Home Assistant with the MQTT integration, connected to the same broker as the strip. The strip's
     device should show 30 entities.
   - **button-card**: HACS → Frontend → search "button-card" → Download, then reload the browser.
2. **Add the templates.** Open the dashboard → pencil (edit) → ⋮ → **Raw configuration editor**. Paste the
   whole `button_card_templates:` block from `mttl-outlet-card.yaml` at the top level, above `views:`. If
   the dashboard already has `button_card_templates:`, add `hc_tile:` and `hc_outlet:` under it. Save.
3. **Add the cards.** In the same editor, or with "Add card → Manual", paste `example-cards.yaml`. Then
   replace `XXXXXXX` with your strip's id, the part after `mttl_` in its entity ids, e.g.
   `switch.mttl_9d270aa_sw1` → `9d270aa`. Use one grid per strip.
4. Pick icons per outlet if you like. Leave out `name:`, because the name comes from the strip.

## Notes

- **Long-press used to open more-info** in the base `hc_tile`. The outlet card moves more-info to double-tap.
- **`triggers_update`** must list the outlet's `_lockN` and the strip's `_all` entity. Otherwise the padlock and
  name won't redraw when only those entities change.
- **Name source.** The name is the outlet switch's friendly name with the device name in front removed. The
  device name is taken from the `… SW All` entity. If you rename the device or entity in HA, that name wins over
  the strip's. To go back to the strip's names, clear the custom name in HA.
- **Locking** is a settings save on the strip. It survives reboots and power cuts. A locked outlet that was on
  comes back on after a power cut. Protection (over-temperature, -current or -power) can still cut a locked outlet.
