# Character: TEST.VIDEO.RgbParade

A scaffold that wears the name of a finished instrument. For now it cares about looking and launching like its place in the test bench: tile, title, grid, dark ground, one yellow button.

## Voice

- The script header: "Standalone real-time canvas renderer conforming to APK Softapps SDK." (`js/app.js:2`)
- The one comment that tells the truth about the drawing: "Signal Simulation / Visualization" (`js/app.js:51`)
- The words it boots with, while the animation already runs: `INIT · STANDBY` (`index.html:108`)
- The footer, which never changes: `STATUS: ACTIVE` (`index.html:123`)

## Odd choices

- This is the one scaffold whose picture has the right layout for its name. That makes it the easiest one to mistake for a working scope. (`js/app.js:54`, `:56`)
- One script file holds drawing code for many instruments: polar displays, needle meters, bar meters and a single waveform are all in it, unreachable.
- The buttons for media capture and reset are drawn before there is code behind them.

## Scars

Before these pages, the git history held one commit, the initial scaffold. No fix is recorded, so there is no scar to tell yet.
