# Meridian

**Live → https://offport.github.io/meridian/**

A minimal world clock — tell the time across zones at a glance.

- **A UTC reference** up top — the neutral, country-free anchor for the slider.
- **Add any city or IANA time zone** (typeahead over every zone the browser knows), **remove** with ×.
- **Scrub the slider** (a plain 00:00 → 00:00 UTC dial) to pin a reference hour: every zone updates to show what its clock reads at that universal time — then **Now** snaps back to live.
- **Day-difference badges** ("next day" / "prev day") so a late night at home reading tomorrow abroad is obvious.
- Handles half-hour zones (e.g. UTC+5:30) and DST correctly, via the browser's `Intl` APIs.

Static, offline-friendly, no accounts, no tracking. Your zone list is saved in this browser's local storage. HUD look; single-file `index.html`.

## Screenshots

A first visit in a private browsing window — the default zones, nothing saved yet.

<p><img src="screenshots/desktop.png" width="640" alt="Desktop: the UTC reference, the slider and the zone list"> <img src="screenshots/phone.png" width="222" alt="Phone: the same clock at phone width"></p>

## Why

Most world clocks answer "what time is it there now?". The question that comes up when
planning a call is the other one: "if it is 14:00 UTC, what does everyone's clock say?".
Meridian puts that on one slider, anchored to UTC so no country is the centre.

## Using it

1. The page opens on five zones: Toronto, London, Dubai, Tokyo and Los Angeles.
2. Type a city or an IANA name such as `Asia/Kolkata` in the add box and pick a match.
   Remove a zone with its ×.
3. Drag the slider to a UTC hour. Every row shows its local time and date at that hour,
   with a "next day" or "prev day" badge when the date differs from UTC's.
4. Press **Now** to go back to the live clock.

Your list is saved in this browser only. Clearing site data resets it to the five defaults.

## How it works

There is no time-zone table in the code. Offsets, daylight saving and zone names all come
from the browser's `Intl.DateTimeFormat`, and the typeahead list from
`Intl.supportedValuesOf("timeZone")`, so the clock is as current as the browser it runs in.
Nothing is fetched at runtime except the two web fonts.

## Running it

Open `index.html`, or serve the folder:

```bash
python -m http.server 8080
# then visit http://localhost:8080/
```

## Files

```
index.html             the whole app: markup, styles and script
manifest.webmanifest   name, colours and icons for Add to Home Screen
icon-192.png           app icons
icon-512.png
screenshots/           the images above
```
