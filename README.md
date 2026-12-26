# Daylog (first version)

A phone-sized web app for scanning business cards, keeping a daily journal and setting follow-up reminders.

> **This version has been replaced by [DayLog 2.0](https://github.com/nehalsinghpunjabi/DayLog-PWA)**, which adds
> accounts, cloud sync, offline support and search. This repository is kept for reference.

<p align="center">
  <img src="docs/scan.png" alt="Daylog's Scan tab, with a Take a photo button and fields for name, company, phone and email" width="300">
</p>

[Open the live page](https://daylog-red.vercel.app)

## What's in it

- **Scan:** photograph a business card, check the fields that were read, and export the contact as a vCard.
- **Journal:** one entry a day.
- **Reminders:** follow-ups that can be exported to a calendar.

## Files

- `index.html`: the whole app.
- `api/scan-card.js`: a Vercel function that sends the photo to LlamaParse and returns the text. It needs a
  `LLAMA_CLOUD_API_KEY` environment variable, set in Vercel and never in the code.

## Known limitation

Entries are saved through `window.storage`, which ordinary browsers don't provide, so saving doesn't work on the
live page. Use DayLog 2.0 instead.
