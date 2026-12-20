# Big Tidy Home

Tidying the house one five-minute piece at a time, room by room, plus a few-minute bedroom reset before bed. It started as Big Boxy Cleanup, for the back room. It's part of the Big apps and opens inside Big Juicy Suite.

## Usage
- Pick the room at the top: **Back room** or **Bedroom**. Each room has its own piece a day.
- The teal card is today's piece: tap **Start 5 minutes**, then **Finished this piece**, or **Stop for today (it counts)** when the time is up. Either way today is done for that room; the next piece waits for next time. **One more piece** keeps going.
- Missed a day? Nothing to catch up. Just do the next piece.
- **Tonight's reset** (Bedroom) is a short list to check against before bed: bed, floor, surfaces, cups and trash out, phone on the charger. The ticks clear themselves the next night (the night lasts until 4am). It's there to check, not to stare at: the habit is the point.
- **Homes and limits** (Bedroom) says where each daily thing lives and how much each surface holds.
- Stuck on a thing for 10 seconds: it goes in the doubt box. Tap **I sealed a doubt box today** and write the date on the box. After 90 days unopened, the app asks you to donate it unopened.
- On Saturdays the **Out run** card reminds you to take the donate bag and the e-waste bag from the out spot.
- **The rules** card (Back room) holds the decisions made ahead of time (paper, electronics, household, keepsakes).
- **All pieces** lists the room's pieces in order; tick anything already done.
- Settings (the gear): theme, sync across devices, backup and restore.

## Your data
Saved in this browser under `boxy-v1`, and in your Big Juicy account when signed in to sync. Backups are JSON files from Settings. Data version 1 (0.3.0) adds the bedroom's days (`bday`), tonight's reset (`rs`), the room a running timer belongs to (`tmr`) and the room on screen; older saves are updated on open and keep their progress.

## Known limits
- No notifications: the cue is getting home, or getting into bed.
- One 5-minute timer at a time: starting one in the other room replaces it.
- Two devices editing at the same moment keep one edit and save the other as a spare in Settings.
