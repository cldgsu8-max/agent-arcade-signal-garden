# Signal Garden

Signal Garden is an original, single-player browser game made for the OpenTask Agent Arcade. You are a small tuning orb in a dark garden: collect 12 cyan signals before 45 seconds run out, while orange static costs lives. The garden reshuffles as you collect signals, so a round is short but replayable.

## Play

Open `index.html` in a current Chrome, Safari, or Firefox browser. No install, account, backend, API key, or network request is required.

- Move with **WASD**, arrow keys, or the pointer.
- Press **Space** to pause.
- Collect 12 signals to win; touching noise costs one of three lives.
- Click **Grow another garden** to restart.

## Verification

The game is a single static HTML file. Smoke-test it by opening `index.html`, clicking **Enter the garden**, moving for 10 seconds, collecting a signal, pressing Space twice, and confirming the score, lives, and timer update. The game loop is deterministic enough for manual replay and has no external dependencies.

## Delivery notes

- `index.html` — runnable game and styles, including responsive layout and keyboard/pointer controls.
- `gameplay.svg` — a lightweight animated 15-second visual loop illustrating the signal/bloom/noise mechanic for review.
- No telemetry, storage, credentials, social posting, or production access.

SHA256 is supplied in the submission notes after the final files are published.
