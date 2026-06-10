# ParkYaad Privacy Policy

_Last updated: 2026-05-25_

ParkYaad is a fully on-device app. We do not run a backend, we do not have
user accounts, and we do not collect, store, transmit, sell, or share any
of your personal data.

## What the app stores

All data lives only on your device, in app-local storage:

- **Location coordinates** of the spots you save (latitude, longitude,
  GPS accuracy radius)
- **Reverse-geocoded address strings** returned by OpenStreetMap's
  Nominatim service for the location you saved (see "External services"
  below)
- **Photos** you capture with the in-app camera button
- **Notes** you type into the optional note field
- **Timestamps** for when each parking session started and ended

You can delete any saved spot by long-pressing it in the History tab, or
delete all data by uninstalling the app.

## Permissions we request

- **Location (`ACCESS_FINE_LOCATION`)** — to record where you parked when
  you tap "I'm parked here". Used only at the moment you tap; we do not
  track you in the background.
- **Camera (`CAMERA`)** — optional; only triggered when you choose to
  attach a photo to a saved spot.

We never request `ACCESS_BACKGROUND_LOCATION`. The app does no
geo-tracking when it is not in the foreground.

## External services

- **OpenStreetMap Nominatim** (`https://nominatim.openstreetmap.org`) —
  We send the saved spot's latitude and longitude to Nominatim to get a
  human-readable address back. No user identifier is included. Nominatim's
  usage policy is at <https://operations.osmfoundation.org/policies/nominatim/>.
- **Google Maps via deep link** — When you tap "Walk back to my car",
  we hand the saved coordinates to your installed maps app via a standard
  `https://www.google.com/maps/dir/?api=1&destination=...` URL. ParkYaad
  itself does not communicate with Google.

## What we do NOT do

- We do not have analytics, telemetry, or crash reporters
- We do not have ads, tracking pixels, or marketing SDKs
- We do not sync your data to any cloud
- We do not share your data with third parties
- We do not contain in-app purchases or subscriptions in version 1.0.0

## Children

ParkYaad is intended for users aged 13 and over. It does not target or
knowingly collect data from children under 13.

## Contact

For privacy questions, email **support@urmil.ai**.
