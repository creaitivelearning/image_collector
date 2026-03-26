# Image Collector

Image Collector is a local web app for two jobs:

- Download up to 75 images from up to 6 exact page URLs
- Extract one clean square logo PNG from up to 8 client website URLs

The app runs on your computer, opens in the browser, and saves results into timestamped folders on your Desktop.

## Requirements

- macOS
- Node.js 18 or newer
- Google Chrome installed in `/Applications/Google Chrome.app`

## Quick Start

1. Clone the repo:

```bash
git clone https://github.com/creaitivelearning/image_collector.git
cd image_collector
```

2. Install dependencies:

```bash
npm install
```

3. Start the app:

```bash
npm start
```

4. Open:

```text
http://localhost:3000
```

## Mac Double-Click Launch

On macOS, you can also double-click `Launch Image Collector.command`.

That launcher will:

- install dependencies if needed
- start the local server
- open the app in your browser

## How It Saves Files

- Image mode saves images to `~/Desktop/<domain>/<timestamp>/`
- Logo PNG mode saves files to `~/Desktop/client-logos/<timestamp>/`

## Notes

- Image mode accepts up to 6 URLs and downloads up to 75 images total.
- Logo PNG mode accepts up to 8 URLs and may take longer on the first run.
- Browser-based fallback uses Google Chrome for tougher pages such as Google/GBP-style results.

## Tests

Run the test suite with:

```bash
npm test
```
