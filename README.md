# Badminton Analytics · Match Dashboard

[![Live demo](https://img.shields.io/badge/Live_demo-8_clips-087F5B)](https://kanfanle233.github.io/badminton-analytics/)
[![D3.js](https://img.shields.io/badge/D3.js-7.9.0-F47838)](https://d3js.org/)
[![Local server](https://img.shields.io/badge/Python-3.10_local_server-3776AB)](#run-locally)
[![License](https://img.shields.io/badge/Code-MIT-238636)](LICENSE)

Follow a shuttle across the court and see how each player moves during a rally. The dashboard plays eight recorded clips with precomputed tracking data. You can explore them in a browser without installing anything.

**[Open the dashboard](https://kanfanle233.github.io/badminton-analytics/)** · [Analyze your own video](https://github.com/kanfanle233/badminton-tracker) · [Browse the sample data](public/data/manifest.json)

[![Badminton dashboard with match video, court positions and detection timeline](https://raw.githubusercontent.com/kanfanle233/badminton-tracker/51da39549e1e40a69568f7f9e3d55b04be47b793/docs/images/frontend_dashboard.png)](https://kanfanle233.github.io/badminton-analytics/)

## Explore a rally

1. Choose a clip from **Video**. Start with **Original** to watch the rally.
2. Switch to **Overlay** to follow the tracking marks. Select **Final Result** to see the rendered analysis.
3. Pause during a fast exchange. Compare the players’ positions on the court with the detection timeline. A gap means the tracker missed an observation.

## Run locally

Python 3.10 can serve the files locally. The dashboard itself runs in JavaScript and includes D3.js.

```bash
git clone https://github.com/kanfanle233/badminton-analytics.git
cd badminton-analytics
python -m http.server 8080 --bind 127.0.0.1
```

Open [localhost:8080](http://localhost:8080/). The page loads its data over HTTP, so opening `index.html` directly can leave the charts empty.

## Project files

| Location | Contents |
| --- | --- |
| [src/charts](src/charts) | Court maps, speed charts and detection timelines |
| [src/videoSync.js](src/videoSync.js) | Keeps charts in step with video playback |
| [public/data/videos](public/data/videos) | Video variants, tracking tables and quality reports for each clip |

## Credits and license

The [Python project](https://github.com/kanfanle233/badminton-tracker) generates the analysis from match footage. It builds on [ychenfen’s tracking pipeline](https://github.com/ychenfen/badminton-pipeline-repro).

The [MIT license](LICENSE) covers project code. [D3.js has its own license](src/vendor/LICENSE). Sample footage and datasets are excluded from the MIT grant.
