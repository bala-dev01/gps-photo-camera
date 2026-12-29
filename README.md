# GPS photo camera

A free web camera that stamps latitude, longitude, place, date and time on every photo. The location is also written into the JPEG's own EXIF data.

Everything is in `index.html`. There is no build step, account or API key.

## Run it

Browsers allow the camera and live location only on an https address (or `localhost`).

- **Local:** `python3 -m http.server 8000`, then open `http://localhost:8000`
- **GitHub Pages:** Settings > Pages > Deploy from a branch > `main`, `/ (root)`

## Features

- Live stamp preview, front and back camera, timer, grid, flashlight where supported
- Decimal or degrees/minutes/seconds, stamp size, position and background
- Notes, save, share, copy Lat/Long, open in Google Maps
- Stamps existing photos using the location saved in them
- Locations typed by hand are labelled as such on the stamp

## Privacy

Photos stay in the browser. When Place name is on, the device's coordinates are sent to [BigDataCloud](https://www.bigdatacloud.com/) to find the area name. Turn it off in Stamp settings to stop that. The font loads from Google Fonts.

BigDataCloud's free service accepts only the device's own current position, so do not use it to look up stored or typed coordinates.
