# Year in Motion

A free, private, Wrapped-style recap of your training year.

Drop in your Strava export and flip through your year as a story: hours, distance, elevation, your training mix, best month, longest streak, biggest day, longest run and your training type. Every card can be turned into a 9:16 image to share.

## Privacy

Your export is read entirely in your browser. Nothing is uploaded or stored.

## How to use it

1. On strava.com, go to **Settings → My Account → Download or Delete Your Account → Request Your Archive**.
2. When Strava emails you the link, download the zip.
3. Open [yearinmotion.app](https://yearinmotion.app) and drop the zip (or just `activities.csv`) onto the page.

## Tech

A single static `index.html`: plain HTML, CSS and JavaScript. It uses [JSZip](https://stuk.github.io/jszip/) to read the export in the browser, and Google Fonts (Anton, Inter). There is no build step.

To run it locally, open `index.html` in a browser.

---

Year in Motion is an independent project and isn't made by or affiliated with Strava.
