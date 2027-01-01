# CO2 table trainer

A timer for dry static breath-hold training. The same hold every round, with a shorter rest before each one.

**Use it:** https://wildflower.github.io/co2-table/

Open it on a phone and add it to your home screen. It then opens full screen and works offline.

- Default table: 1:30 hold, 8 rounds, rests from 2:00 down to 0:15 (about 21 minutes). All four numbers are adjustable, up to 20 rounds.
- Rest: a beep at 10 seconds to go, then 5, 4, 3, 2, 1, then a start sound.
- Hold: a marker every 30 seconds, a beep 10 seconds before the target, then each of the last 5 seconds.
- End a hold early and it counts as cut short. The summary shows full holds, holds cut short and total hold time.
- **One breath mode:** one beep every set period (default one a minute for ten breaths) and nothing in between. Take a single breath on the beep, then hold until the next.

No sign-up and nothing collected. Settings are saved in your own browser.

## Safety

Dry training only. Sit or lie down. Never in water, and never alone in water. This is a timer and it does not know how you are.

## Files

One page (`index.html`), a home-screen manifest, an offline worker (`sw.js`) and an icon. No build step.
