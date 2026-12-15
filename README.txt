# E44M10 Map Reader (prototype v0.1)

## Android installation
1. Extract this ZIP into a folder served from an HTTPS static host (or localhost).
2. Open the hosted `index.html` in Chrome on Android.
3. Chrome menu → **Install app** / **Add to Home screen**.
4. Open once while online so the app shell is cached. The app interface then works offline.

This is an installable offline-capable web app (PWA), not a signed native APK.

## Current features
- Load a local map image or PDF from the phone.
- GPS own-position readout (GPS reception may work without internet).
- Distance, true bearing, Grid Bearing (GB) and Magnetic Bearing (MB) between coordinates.\n- GB uses user-entered grid convergence; MB uses user-entered magnetic declination.
- Validate 8-digit GR format and split Easting/Northing digits.
- Save named objects with coordinates locally on device.

## Important limitations
- This prototype does **not** yet convert E44M10 grid references to latitude/longitude. Correct conversion needs verified grid zone, datum/projection, map grid calibration and map-sheet metadata.
- Grid Bearing and Magnetic Bearing are calculated using manually entered grid convergence and magnetic declination. These values must be verified for the map location/date; the app does not automatically derive them.
- PDF viewer uses the phone browser's built-in PDF renderer; tap-to-mark works on image maps only.
- Offline reverse-geocoding (village/district/country names) needs an offline geographic database, which is not included.
- GPS accuracy depends on phone hardware, satellite reception and permissions. Do not use this prototype for safety-critical or operational navigation.

## Files
- `index.html` app
- `manifest.webmanifest` install metadata
- `sw.js` offline app-shell cache
