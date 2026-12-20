# Workout calendar

A wall-calendar workout tracker that installs on iPhone as a Home Screen app.

- Tap a day to see its exercises, open an exercise to log 3 sets (target weight and reps vs actual).
- Voice or typed logging: "bench press 135 for 7 reps", "squats 225 x 5", "undo".
- Works offline. Data stays on the device; use **Back up** / **Restore** to save it to a file.

Install: open the GitHub Pages link in Safari, tap Share, then Add to Home Screen.

## Run the whole workout with Siri

Opening the app with `?log=<what you said>` runs that command, for example
`https://imorbust-lang.github.io/workout-calendar/?log=bench%20135%20for%207`.
An iOS Shortcut (Dictate Text → URL Encode → Open URLs) makes "Hey Siri, Lift Log" work: say only the shortcut name, wait for it to listen, then say the command. Siri ignores words said after the name in the same breath, and generic names like "gym" go to Maps or the Fitness app.

| Say | What happens |
|---|---|
| today, tomorrow, yesterday, next day, previous day | pick a day |
| friday, last friday, next tuesday, december 22nd, the 3rd | pick a day |
| add bench press / start squat / go to bench | add or open an exercise on that day |
| bench 135 for 7, squats 225 x 5 | log a set |
| done / next set | finish the current set at its target |
| did 6 | finish the current set with 6 reps |
| target 145 for 8 | change the current set's target |
| one more set / remove a set | add or drop a set |
| next start 155 | set the next start weight |
| next exercise, what's next | move on, or show what's up next |
| copy last week | copy the exercises from 7 days earlier |
| remove deadlift, undo | remove an exercise, undo the last change |

The selected day, open exercise and undo history carry over from one command to the next.
iOS opens shortcut links in Safari, not in the Home Screen app, so use the app in Safari when using Siri.

## Automatic cloud backup

**Cloud backup** in the footer saves all workouts to `backups/YYYY-MM-DD.json` in a private
GitHub repo a few seconds after every change (one file per day, so older days stay as history).
It needs a fine-grained GitHub token with Contents read/write on that repo only; the token stays on
the device. **Restore from cloud** loads the newest backup, keeping any day the device has more sets done on.
