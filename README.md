# Timer

A focus timer for harsh.bet/timer. Pick a session, a length and a scene, then leave it on your screen.

Sessions: Pomodoro (25 minutes, then a 5 minute break, with a 15 minute break after four), deep work (50), meditation (10), reading (25), and a plain break (10). Lengths can also be 5, 15, 90, or any custom value from 1 to 180 minutes.

Scenes are drawn on a canvas: forest, birds, rain, ocean, night, meadow, embers, and snow. Move the pointer to stir them. Click empty space for a ripple, a scatter, or a gust. The gear hides the options for a bigger clock. The controls fade after a few idle seconds and come back on a tap. Full screen hides them at once and asks the screen to stay awake.

The clock stores an end time, so switching apps does not drift the countdown. A chime plays when a block ends, plus a notification if you turned that on. Pomodoro blocks continue into the next phase while the tab stays open. Scene sound is optional (stream, breeze, rain, ocean, low hum, soft wind, fire, wind) and is made in the browser with no audio files.

```bash
npm install
npm test
npm run typecheck
npm run dev
```

Dev server: http://localhost:5173/timer/
