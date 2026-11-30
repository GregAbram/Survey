# Survey

Sets up a room for the [Locator](https://github.com/GregAbram/Locator) apps.
It measures the room's wall-mounted AprilTags (tagStandard41h12) and saves
`room_config.json` plus a **room code**, a QR code holding the whole survey, for
the other devices to scan. Quest 3 and iPhone. **Survey with the Quest when you
can**: it measures tag orientation several times more consistently than an
iPhone.

**[User guide](USER_GUIDE.md)** - how to use the app on Quest and iPhone.

Unity 6000.3.10f1, with [edu.tacc.apriltags](https://github.com/GregAbram/AprilTags).

## Where the room's frame comes from

Apps such as PVAR and ABRAR place their data at fixed room coordinates, so the
room's frame has to be the same every time it's surveyed. With AprilTags 0.8 it
can come from a **base config**: a `room_base.json` that places one or more
reference tags in the room's frame, measured by hand. For example, tag 7 on a
wall, its center 1.42 m above the floor:

```json
{
  "name": "TACC room",
  "learnUnlistedTags": true,
  "defaultTagSizeMeters": 0.0944,
  "tags": [
    { "id": 7, "x": 0.0, "y": 1.4224, "z": 0.0, "yawDegrees": 0.0, "sizeMeters": 0.0944, "measured": true }
  ]
}
```

That puts the origin on the floor below tag 7, +X to the right facing it, +Y
up and +Z into its wall. A reference tag's yaw must be a multiple of 90°,
since snap-to-walls keeps it fixed. Put the file on the Quest before a new
survey:

```bash
adb push room_base.json /sdcard/AprilTags/room_base.json
```

(on iPhone, `room_base.json` in the app's folder). A new survey then anchors
on a reference tag and learns the others in its frame. **Without a base
config, the first tag you see defines the room**: its center is the origin.

## Surveying a room

1. Set the room name and the printed tag size (the black square's edge, in cm).
   On Quest, left trigger edits the name and left grip edits the size, using
   the system keyboard. On iPhone, use the fields at the top.
2. Look at a tag from about 0.5-1 m away: a reference tag if there's a base
   config, otherwise any tag, which then defines the room.
3. Walk around and look at every other tag from close up until each is learned
   (green).
4. Save (Quest: right trigger; iPhone: Save). This writes `room_config.json`,
   `room_code.png` and `room_code.txt` to the app's files:
   - Quest: `adb pull /sdcard/Android/data/edu.utexas.tacc.survey/files/room_code.png`
   - iPhone: Files app > On My iPhone > Survey (the code also shows on screen
     for other phones to scan)
5. Print the code and put it up in the room.

On save, the learned tags are squared to the walls (turned about the anchor
tag), and on Quest the survey is also written to `/sdcard/AprilTags`. Every
other app built on the AprilTags package on that headset then uses the room at
startup, without scanning the code. That needs All files access, granted once:

```bash
adb shell appops set edu.utexas.tacc.survey MANAGE_EXTERNAL_STORAGE allow
```

Changing the tag size, or **New survey** (Quest: X twice; iPhone: Start
over), starts again: from the base config if there is one, otherwise from
nothing. Otherwise, the next run extends the saved survey.

## Building

Menu **Tools > Survey**, or batchmode `SurveyApp.BuildIOS` / `SurveyApp.BuildQuest`
(see the Locator README). Bundle ID `edu.utexas.tacc.survey`.
