# Safekeeper changelog

## v0.7.8

- **Every question and name box follows your look.** Many of them had stock purple buttons, and stayed light in the dark looks

## v0.7.7

- **Waiting screens say what is happening**: restoring shows the file it is on, checking a snapshot shows which file of how many with a bar, and both show the time so far and the time left

## v0.7.6

- Double-tap a word in any text box to select it, like everywhere else on the phone. Before, a double tap only moved the cursor

## v0.7.5

- Fixed a rare crash when starting a long job while the phone was very busy: the progress notification has to appear within a few seconds, and if the screen was stalled Android closed the app. It now starts in a way that has no such deadline

## v0.7.4

- Back up now, Restore and Verify keep running while you use other apps, with a progress notification. Before, Android paused them soon after you switched away
- A backup you started is still recorded in the log and on the backup card if you close Safekeeper before it finishes, and reopening the app shows it still running instead of letting you start a second copy
- When backups are saved inside a folder being backed up, they are left out of the backup. Before, each snapshot held all the earlier ones and a mirror copied itself into itself, one level deeper each run. The backup editor also points this out, since a backup on the same phone won't help if the phone is lost

## v0.7.3

- Fixed the thin bright horizontal lines across the moving background: the strips of light were drawn overlapping by a pixel, so every strip edge showed. They now meet exactly and fade smoothly

## v0.7.2

- Rows that scroll sideways (chips, filters, tabs) now fade at the edge where there is more, show a small arrow you can tap, and nudge once when first shown, so it is clear there is more to scroll to

## v0.7.1

- The moving background holds still while Battery Saver is on, so it uses next to no power then. It still changes with what the app is doing

## v0.7.0

- While a backup runs the background shield fills from the bottom, file by file
- The background answers your finger: a tap sends rings out and pops what it lands on, and dragging or scrolling leaves a wake and stirs the scene. Saving, adding, deleting and finishing things send a wave of colour through it, and an error gives a red shudder
- The animated background now has a picture of its own behind everything: a shield. It is faint, so text stays easy to read
- Aqua changes far more through the day: a rose dawn, gold sunrise, turquoise morning, deep azure noon, warm afternoon, orange sunset, violet dusk and a real dark night with the moon shimmering through the water and glowing plankton. Now and then a cloud passes over and the light dims
- Super's space changes with the time of day too: a dark night with brighter stars, a rose dawn, teal morning, cobalt noon and a red and amber sunset
- Opening the app no longer sprays a burst of fast symbols across the background; celebrations are a gentle lift of a few symbols, and only for something you just did

## v0.6.0

- The background shows the state of your backups: busy while one runs, an anxious amber when one failed, a waiting yellow when one is long overdue, and a calm settled green when they are all fresh. A backup that finishes well gets a burst

## v0.5.19

- The symbols drifting in the background are smaller and fainter so they no longer crowd text; selected segments and chips are readable in every look (including Super); the warning banner at the top has a solid backing so its text is easy to read

## v0.5.18

- The animated background is now drawn directly on the screen at full sharpness instead of a small picture stretched up, so it is smooth and no longer looks pixelated; the grain over it is much subtler, and long tab names (like Feedback) shrink to fit instead of being cut off

## v0.5.17

- At night the animated background gets a stronger wash, so text stays easy to read on dark scenes

## v0.5.16

- Each app's animated scene now has its own drifting symbols (maths signs in Abacus, notes in Echo, arrows in Wayfinder and so on), and the scene is a little clearer while text stays easy to read
- Animated backgrounds reworked after your report: they are drawn at a higher resolution and smoothly at 24 frames a second without slowing the app down, and no longer show horizontal lines

## v0.5.15

- Every app window now has the animated scene behind it, in the app's own colour (for example orange water in Abacus, green in Pulse, purple in Scribble), following your Aqua, Bliss or Super look and the real sunrise and sunset. Motion Reduced shows a still picture and Off turns it off
- Help buttons (?) explain the more confusing settings

## v0.5.14

- Fixed a gap above the keyboard in screens with a bottom tab bar: the tab bar now steps aside while you type, so you can see what you are writing

## v0.5.13

- Loading a backup's snapshots now says what it is doing

## v0.5.12

- New settings for what a new backup starts with: charging only, Wi-Fi only, skip hidden files and how many snapshots to keep

## v0.5.11

- New settings: only be told about problems, and how much history to keep
- Text size and accent colour chosen in Control Room now apply here
- New Rotate with the phone switch in Settings

## v0.5.10

- Loading screens now say what they are doing instead of showing a bare spinner
- Wording tidied so no sentence needs a dash

## v0.5.9

- Widgets show a realistic preview in the widget list, so you can see what you're adding
- Fixed a crash when moving around with arrow keys or Tab while a screen was closing

## v0.5.8

- The Backup widget wakes the phone far less often; it refreshes itself after each backup
- Lighter on the battery: in the Super look the drifting sparkles settle after a few seconds without a touch (the next tap wakes them), so a screen you're reading no longer redraws 25 times a second

## v0.5.7

- Changing the look in Control Room now restyles this app's widgets straight away, with no refresh or restart

## v0.5.6

- Widgets: choose the title colour in each widget's settings (automatic, white, dark, Aqua blue, Super pink or gold), on top of the background looks

## v0.5.5

- Widgets can now match your look: new Bliss blue and Super neon backgrounds, and “Match my Wonderdesk look” follows whatever Control Room is set to

## v0.5.4

- Fixed the Backup widget not refreshing after a backup
- Fixes from a full round of stress testing on every screen

## v0.5.3

- Tap the tab you're already on to glide back to the top of its list
- New Backup widget: when your backup last ran, with a Back up now button
- Nothing required stays hidden: if Android is blocking something the app needs, a slim banner says what and takes you straight to the switch, and Settings › Permissions and access lists everything with its state

## v0.5.2

- Backup list animates as backups are added or removed
- Smoother everywhere: new screens, tabs and Settings ease in instead of snapping, and buttons, tabs, chips and switches give a light tap you can feel (following your phone's touch-feedback setting)
- Android's predictive back: the back gesture shows a live preview of where you're going
- Super look: tap sparkles now match Bliss Player: soft glowing sparks with trails, drifting rainbow colours and a faint aurora, instead of big solid circles

## v0.5.1

- Much faster and smoother: the app is now built optimised (the way Play Store apps are), so screens open quicker, scrolling is fluid and the APK is about a quarter of the size
- Screens and lists no longer decode pictures on the main thread, and skip redrawing parts that didn't change

## v0.5.0

- Fixed a crash when two backups had the same name
- Works properly in landscape: tabs move to a rail at the side so the content keeps its height, and screens that ran out of room now scroll
- If the app ever crashes it says so next time it opens and offers to send a report (only the error, app version and phone model, with file names and links removed). Turn on automatic sending in Control Room › Wonderdesk
- Lists can no longer crash when two items share a name

## v0.4.0

- Polish and stability fixes from the suite-wide test pass
- If the app ever crashes or freezes, a report goes to Control Room so it can be shared and fixed
- App icon art is larger and fills its tile without being cut off

## v0.3.1

- App icon redrawn so nothing is cut off: round icons fill the space, the rest sit on an Aqua tile
- Smoother and lighter on the battery: the window background no longer animates, tap effects sleep until you tap, and nothing ticks while the app is in the background
- Opening the app no longer waits on Control Room to read the suite look

## v0.3.0

- Automatic, scheduled snapshots of your folders
- Verified ZIP backups and mirrors with restore
