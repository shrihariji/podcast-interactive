# Recruiting Homemakers – Interactive Podcast (demo)

A static web module. Copy the whole `site` folder to any web server (it needs normal HTTP range support, which every real host has).

## Put it inside an app or LMS
    <iframe src="https://YOUR-HOST/podcast/?embed=1" allow="autoplay; microphone" style="width:100%;aspect-ratio:16/10;border:0"></iframe>

`?embed=1` hides the brand header. The page sends `postMessage` events to the host app:

| event | data |
|---|---|
| `start` | – |
| `answer` | `question` (where / open / csr / reply), `correct`, `picked` |
| `practised` | learner recorded a practice answer (audio stays on the device) |
| `complete` | `score`, `max`, `answers` |

    window.addEventListener('message', e => { if (e.data && e.data.source === 'podcast-interactive') console.log(e.data) })

A SCORM / xAPI wrapper can be added for LMS score tracking.
