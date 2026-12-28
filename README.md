# AutoRest · Sleep Tracker

Log your sleep, compare nights, and see how far you are from your sleep goal over the last 14 days. AutoRest runs in your browser and keeps your logs on your device.

**[Open AutoRest](https://ben-bacs.github.io/Sleep-Tracker/)** · [Run locally](#run-locally) · [How the scores work](./DOCUMENTATION.md)

<p align="center">
  <img src="./demo.gif" width="360" alt="AutoRest switches from a 6 h 9 min night to a 7 h 12 min night, then opens History to show the 14-day averages and four-week sleep rating heatmap.">
  <br>
  <em>Comparing two nights and exploring History with sample data.</em>
</p>

## Try it with sample data

1. In **Today**, use the arrows to compare sleep stages, time asleep, and sleep ratings across nights.
2. Open **History** and switch between 7, 14, and 30 days to see how your averages change.
3. To start your own log, create a profile from the profile menu, set your sleep goal, and open **Day/Edit**.

## What you can track

- **Sleep Bank** compares sleep duration with your goal over a rolling 14-day window. Longer nights can offset shorter ones.
- **History** shows a four-week rating heatmap and helps you explore how habits like reading or drinking caffeine relate to your sleep.
- **Clock** plays rain, ocean waves, pink noise, and brown noise generated in the browser.

Sleep ratings and readiness scores are estimates. See the [calculation details](./DOCUMENTATION.md) for the assumptions behind them.

## Keep a backup

Each profile has separate logs and settings in browser storage. Clearing site data can erase them. Use **Settings** to export a JSON backup before switching browsers or devices. You can restore it later or export a CSV for analysis.

Reloading the sample dataset replaces the active profile’s logs. Use a separate profile to experiment.

## Run locally

Install Node.js and npm, then run the following commands.

```bash
git clone https://github.com/ben-bacs/Sleep-Tracker.git
cd Sleep-Tracker
npm ci
npm run dev
```

Open the local URL printed by Vite. Run `npm run build` to create a production build in `dist/`.

## Deploy to GitHub Pages

[![Deploy to GitHub Pages](https://github.com/ben-bacs/Sleep-Tracker/actions/workflows/deploy.yml/badge.svg)](https://github.com/ben-bacs/Sleep-Tracker/actions/workflows/deploy.yml)

In **Settings → Pages**, choose **GitHub Actions** as the deployment source. The [workflow](./.github/workflows/deploy.yml) builds the app on pushes to `main` and on pull requests.

## License

MIT
