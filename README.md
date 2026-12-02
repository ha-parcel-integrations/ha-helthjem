# Helthjem Parcel Tracker

<!-- ha-marketplace:exclude-start -->
[![Release](https://img.shields.io/github/v/release/ha-parcel-integrations/ha-helthjem.svg)](https://github.com/ha-parcel-integrations/ha-helthjem/releases)
[![Downloads](https://img.shields.io/github/downloads/ha-parcel-integrations/ha-helthjem/total.svg)](https://github.com/ha-parcel-integrations/ha-helthjem/releases)
[![Marketplace](https://img.shields.io/badge/Marketplace-Custom-41BDF5.svg)](https://hacs.xyz)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!-- ha-marketplace:exclude-end -->

> 📦 Part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/), a family of package-tracking integrations for Home Assistant that all publish the same parcel format, statuses and events, so they plug into cross-carrier automations and the optional [Parcel Aggregator](https://github.com/ha-parcel-integrations/ha-parcel-aggregator). Browse the other carriers on the website.
>
> 💬 Questions or feedback? Join the discussion on the [Home Assistant community](https://community.home-assistant.io/t/packages-postnl-dhl-nl-dpd-and-gls-parcel-integration/112433/).

A custom Home Assistant integration that tracks your [Helthjem](https://helthjem.no) parcels. Helthjem is a Norwegian home-delivery carrier (built on Amedia's newspaper-distribution network) that many Norwegian webshops use. No account is needed — you enter the parcel reference yourself, just like on Helthjem's own tracking page, and the integration reads the same keyless endpoint that page uses.

> ℹ️ A parcel's normal journey — registered, in transit, out for delivery, delivered — is confirmed against real parcels. Less common outcomes, such as a parcel held for collection or returned, have not been seen yet and log a warning asking you to report them; please [open an issue](https://github.com/ha-parcel-integrations/ha-helthjem/issues/new) if you see one.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Options](#options)
- [Dynamic polling](#dynamic-polling)
- [Removal](#removal)
- [Sensors](#sensors)
- [Parcel status reference](#parcel-status-reference)
- [Events](#events)
- [Services](#services)
- [Examples](#examples)
- [Debugging](#debugging)
- [Troubleshooting](#troubleshooting)
- [Related integrations](#related-integrations)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)

## Features

- Track any number of Helthjem parcels by tracking code — no account needed
- Per-parcel sensor with the canonical status (`registered` / `in_transit` / `out_for_delivery` / `delivered` / …), Helthjem's own status code, the estimated delivery date and a tracking deep-link
- Summary sensors: incoming parcels, next delivery, parcels en route to a pickup point, parcels awaiting pickup, recently delivered parcels
- Read-only **Deliveries** calendar with the estimated delivery dates
- `helthjem.track_parcel` / `helthjem.untrack_parcel` services, so a dashboard button can add a parcel
- Events + device triggers for no-code automations (parcel registered, status changed, delivered, delivery time changed)
- Opt-in per-parcel status history
- Manual refresh button and a diagnostic last-update sensor

## Requirements

- A Helthjem parcel and its reference number (from the shipping
  confirmation email) — no account needed

<!-- ha-marketplace:exclude-start -->
## Installation

### Marketplace (recommended)

1. In the Marketplace, choose the three-dot menu → **Custom repositories**.
2. Add `https://github.com/ha-parcel-integrations/ha-helthjem` as an **Integration**.
3. Install **Helthjem**.
4. Restart Home Assistant if it asks you to.

Or click the button below to open it directly in the Marketplace:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ha-parcel-integrations&repository=ha-helthjem&category=integration)

### Manual

Copy `custom_components/helthjem` into your `config/custom_components/` folder and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=helthjem)

Or set it up by hand: add the integration via **Settings → Devices & Services → Add Integration → Helthjem**. There is nothing to fill in: the hub is created immediately (Helthjem tracking needs no account).

Then add parcels via the integration's **Configure** dialog, the [`helthjem.track_parcel`](#services) service, or a [dashboard button](examples/dashboards/add_parcel_card.yaml). The tracking code is on your shipping confirmation email or the missed-delivery card.

## Options

Open **Configure** on the integration entry:

| Section | Option | Default | Description |
|---|---|---|---|
| Parcels | Add / remove | — | Manage the tracked tracking codes. Changes apply immediately, no restart. |
| Delivered parcels | Filter by / amount | last 7 days | How long delivered parcels stay visible on the delivered sensor. |
| Parcel history | Include status history | off | Adds a `history` attribute per parcel with each status update. |

## Dynamic polling

Instead of polling Helthjem at the same rate around the clock, the integration
adjusts its own cadence to what your tracked parcels are actually doing:

- **Quiet hours** — no polling between 00:00–06:00 local time, aside from one
  catch-up check at each end of that window (around midnight and around 6
  AM).
- **Hot (every 15 min)** — at least one tracked, not-yet-delivered parcel is
  `out_for_delivery`, starting an hour before its estimated delivery time (or
  immediately if no time is known).
- **Mid (every 45 min)** — anything else still in flight (registered, in
  transit, at a pickup point, or an exception).
- **Fully stopped** — nothing is tracked, or every tracked parcel has been
  delivered. Polling resumes immediately the moment a parcel is tracked
  again, via the options flow, the `track_parcel` service, or a dashboard
  button.
- A small, fixed per-hub offset is added on top, so not every Helthjem hub
  out there polls at exactly the same second.

## Removal

Standard HA removal applies: **Settings → Devices & Services → Helthjem → ⋮ → Delete**. Nothing is stored on Helthjem's side.

## Sensors

| Entity | Description |
|---|---|
| `sensor.helthjem_incoming_parcels` | Number of active tracked parcels, full list under the `parcels` attribute |
| `sensor.helthjem_parcel_<code>` | One per tracked parcel; state is the canonical status, attributes carry the full normalised parcel |
| `sensor.helthjem_next_delivery` | Earliest expected delivery moment across all active parcels whose delivery day has not passed |
| `sensor.helthjem_en_route_to_pickup_point` | Number of parcels heading for a pickup point that have not arrived yet, full list under the `parcels` attribute |
| `sensor.helthjem_awaiting_pickup` | Number of parcels currently waiting to be collected (`at_pickup_point`), full list under the `parcels` attribute |
| `sensor.helthjem_delivered_parcels` | Recently delivered parcels (see the retention option) |
| `calendar.helthjem_deliveries` | Read-only calendar of expected deliveries (a date-only estimate is an all-day event), no extra API calls |
| `sensor.helthjem_last_successful_update` | Diagnostic: when Helthjem was last polled successfully |

A delivered parcel moves from its per-parcel sensor to the delivered sensor automatically.

A **Deliveries** calendar entity is also created, showing estimated delivery
dates for active parcels — read-only, no extra API calls.

A **Refresh** button entity forces an immediate poll, without waiting for the
next scheduled interval.

## Parcel status reference

The `status` field is the carrier-agnostic enum shared by the whole integration family:

| Status | Meaning |
|---|---|
| `registered` | Announced / received by Helthjem |
| `in_transit` | In the sorting network |
| `out_for_delivery` | With the courier today |
| `at_pickup_point` | Waiting for you at a service point |
| `delivered` | Delivered |
| `returning` | Going back to the sender |
| `problem` | Helthjem reports an exception |
| `unknown` | Not yet scanned, or a status we have not mapped yet |

Helthjem's own status code is always available as `raw_status`. The mapping from
those codes onto this enum is still being confirmed against real parcels, so an
unmapped code shows as `unknown` and logs a one-time warning asking you to
report it.

## Events

The integration fires these on the event bus (also available as device triggers on the Helthjem device):

| Event | When |
|---|---|
| `helthjem_parcel_registered` | A new parcel appears in the active list |
| `helthjem_parcel_status_changed` | A parcel's canonical status changes (`old_status` / `new_status` in the payload), except the final hop to delivered |
| `helthjem_parcel_delivered` | A parcel is delivered |
| `helthjem_parcel_delivery_time_changed` | The estimated delivery date changes |

Every payload is the full normalised parcel plus the hub's `device_id`. Events are suppressed on the first refresh after start-up.

## Services

| Service | Fields | Description |
|---|---|---|
| `helthjem.track_parcel` | `tracking_code`, `contents` (optional) | Start tracking a parcel |
| `helthjem.untrack_parcel` | `tracking_code` | Stop tracking a parcel |
| `helthjem.update_contents` | `tracking_code`, `contents` | Set, replace or clear (empty text) a note on what is in a parcel |

The `contents` text is stored locally, never sent to Helthjem, and fills the parcel's `contents` field; it titles the parcel's calendar event and shows on the next-delivery sensor.

## Examples

Ready-to-paste automations and dashboard snippets live in [`examples/`](examples/), including tracking a new parcel straight from a dashboard.

### Community Lovelace cards

Third-party cards that work with this integration's sensors:

- [jonisnet/ha-parcel-card](https://github.com/jonisnet/ha-parcel-card)
- [klaptafel/ha-package-tracker-card](https://github.com/klaptafel/ha-package-tracker-card)

## Debugging

```yaml
logger:
  logs:
    custom_components.helthjem: debug
```

## Troubleshooting

- **A parcel shows `unknown`** — Helthjem has not scanned it yet (their API returns no data for the reference until the first scan), or the reference is wrong. It will pick up automatically once scanned.
- **A status logs "Unrecognised Helthjem status"** — please [open an issue](https://github.com/ha-parcel-integrations/ha-helthjem/issues/new?template=unrecognised_status.yml) with the logged line so the mapping can be extended.

## Related integrations

This integration is part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/) — a family of
parcel-carrier integrations that all publish the same canonical parcel format,
statuses and events.

- [**Parcel Aggregator**](https://github.com/ha-parcel-integrations/ha-parcel-aggregator) rolls every installed carrier
  up into one set of sensors.
- Browse [the organisation](https://ha-parcel-integrations.github.io/) for the current list of supported carriers.

## Disclaimer

This is an independent, community-built project. It is not affiliated with, endorsed by, sponsored by, or supported by Helthjem, Home Assistant, or any other third party referenced in this project. Please don't contact Helthjem for support with this integration.

All third-party trademarks, trade names, product names, logos, and other brand assets are the property of their respective owners. References to them are solely to identify the relevant carrier or service and do not imply affiliation, sponsorship, or endorsement. Nothing in this project grants or implies any licence or right to use third-party brand assets.

This integration may rely on public, unofficial, or undocumented carrier interfaces, accessed with your own account or API key where required. These may change or be withdrawn without notice and may be subject to Helthjem's terms. Data is sent only to Helthjem's own services or those of its group; this project operates no servers of its own. You are responsible for ensuring that your use complies with applicable law and those terms. Use is at your own risk; see the [licence](LICENSE) for warranty limitations.

This integration uses the same public tracking endpoint as the Helthjem consumer website.

## Contributing

Pull requests and issues are welcome. Please open an issue before
submitting a large change.

## License

[MIT](LICENSE)
