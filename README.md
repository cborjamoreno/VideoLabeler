# Video Annotator — point and bounding box annotations

A small, portable GUI to watch a video, pause it, and annotate on the paused
frame the **apparitions** of animals (a box on one frame) and their **actions**
(a time interval with a box where it starts and another where it ends).
Everything is exported to a few plain CSV files.

No segmentation, no models, no GPU — it only needs PyQt6, OpenCV and NumPy.

## Install

```bash
pip install -r requirements.txt
```

Python 3.9+ is enough. If you use conda:

```bash
conda create -n videolabeler python=3.10
conda activate videolabeler
pip install -r requirements.txt
```

## Run

```bash
python app.py
```

Then press **Open Video** and pick a file (`.mp4`, `.avi`, `.mov`, `.mkv`, …).

To hand the tool to someone who has no Python — a single `.exe` on Windows or a
double-clickable `.app` on macOS — see [PACKAGING.md](PACKAGING.md).

## Ubuntu

There is no prebuilt Linux executable in the repository: either run from
source or build one yourself. Tested on Ubuntu 22.04 (Python 3.10).

**From source.** Ubuntu's Python needs `venv` and, for Qt 6.5+, the
`libxcb-cursor0` library — without it the app dies at startup with
*"Could not load the Qt platform plugin xcb"*.

```bash
sudo apt install python3-venv python3-pip libxcb-cursor0
cd VideoLabeler
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Next time it is just:

```bash
cd VideoLabeler
source .venv/bin/activate
python app.py
```

**As an executable.** From the same activated environment:

```bash
pip install pyinstaller
pyinstaller videolabeler.spec
./dist/VideoLabeler
```

`dist/VideoLabeler` is a single file that runs without Python on other Linux
machines with the same or a newer glibc (build on the oldest Ubuntu you need
to support). Copy it somewhere writable — it saves its CSVs to an
`annotations` folder next to itself. If it lost its execute bit on the way
(e.g. through a zip or a download), run `chmod +x VideoLabeler`.

## Workflow

1. **Open Video**.
2. Press **Play** (or `Space`) and watch — with sound, if the video has any.
3. Rewind a few seconds with **« 5s** (`←`), then land on the exact frame you
   want with **−1f** / **+1f** (`Shift`+`←`/`→`). Clicking anywhere on the
   progress bar jumps straight there.
4. Annotate (the tool pauses playback):
   * **Apparition** — click two opposite corners of a box around the animal,
     then pick its species (or type a new one). The tool stays armed, so you can
     box several animals on that frame; press it again or `Esc` to disarm.
   * **Action** — see below.
5. **Save CSVs** when done (or `Ctrl+S`). No dialog: the app creates its own
   output folder and tells you where it wrote the files.
6. **Export video** (optional) writes `<video>_annotated.mp4` into the same
   folder: the whole video with the annotations drawn exactly as the display
   shows them (boxes, captions, the in-progress banner). With `ffmpeg`
   installed (`sudo apt install ffmpeg` on Ubuntu) it is H.264 and keeps the
   original sound; without it, OpenCV writes an `mp4v` file with no sound.
   It is large (a 74-minute 1080p video gave 3.4 GB; the app warns first if
   the disk may not have room), and a failed or cancelled export leaves
   no file behind.

### Actions

An action is an interval of one of these types, each with its colour:

| Type | Individuals |
|---|---|
| Interaction | two or more, of any species — the same one too (two crabs fighting) |
| Passing | one |
| Shelter use | one |
| Foraging | one |
| Presence | one |
| Approach | one (moving in on the bait / prey) |
| Consume | one (eating it) |

1. On the frame where it **starts**, press **Action** and click two corners
   around where it happens.
2. Pick the **type** and the **species** doing it. For an interaction, set how
   many **individuals** take part and the species of each one. Every species
   box lists the species used so far; typing a new name adds it.
3. The action is now **in progress**: it appears in the **In progress** panel
   (bottom right), selected, and the button under the panel reads **End …** in
   its type's colour (e.g. a red **End Interaction**). Play or skip to the frame
   where the action **ends** and press it: the action ends on that frame.
4. The app then asks for the **end box**: click two corners around where the
   action ends — the animals may well have moved. To leave it without an end
   box, press `Esc` (or the Action button, now **Skip end box**).

Between the two ends a dashed guide box slides from the start box to the end
box, and a banner at the top of the frame lists the actions in progress.

**Intermediate boxes.** A straight slide from start to end is a poor guess for a
long action or a winding path. Go to any frame inside the action where the guide
box drifts off the animal, select the action (or leave nothing selected if it is
the only one on the frame) and press `K` — or right-click it → **Add
intermediate box on this frame** — then click two corners around the animal.
Add as many as needed: the guide box then slides from each drawn box to the
next.

Selecting an action in the list opens the **Boxes** panel above **In progress**:
it lists the action's start box, its intermediate boxes and its end box in time
order, with their frame, time and coordinates, and reminds you that `K` adds
one. Clicking a row goes to that frame; the row of the frame on screen is
highlighted. Its buttons add (or redraw) a box on the current frame and remove
the intermediate box of the current frame. On a frame that already has one, `K` redraws it and right-click offers
**Remove intermediate box**. On the action's first / last frame, `K` redraws its
start / end box instead. `Ctrl+Z` undoes any of these. Intermediate boxes are
drawn solid, captioned `BOX`; the list row counts them (`+3 boxes`) and its
tooltip gives their frames.

**Actions that follow a Presence.** Approach, Consume and the other actions of
one individual happen while that individual is tracked by its Presence, so
they can reuse its boxes instead of drawing them again. On the frame where the
action starts, right-click the Presence (on the video or in the list) →
**<species> starts an action here** → pick the type. Nothing to draw: the action
takes the Presence's box on that frame. On its last frame press `E` (or
**End …**) and it ends there with the Presence's box, again without drawing.
Its boxes are always the Presence's: its box on the start and end frames and
every box the Presence has in between. Fixing the Presence (`K` on the
action adds or redraws a box of the Presence) fixes the action too. It is drawn
just inside the Presence's box so both show. `S` / `E` move its start / end
within the Presence; right-click → **Stop following the Presence** gives it
boxes of its own from then on. The CSVs do not change: the action is saved with
its own boxes like any other, and on loading, an action whose boxes are exactly
its Presence's follows it again.

**Several actions at once.** **Action** always starts a new action, whatever is
already in progress — say, a crab foraging while two others fight. The **In
progress** panel lists them all, newest first, with their colour, species and
start time. Click the one to end and press **End …** (it takes that action's
colour), or double-click it; the others keep running. Selecting an action in
either list selects it in the other too.

`E` does the same as **End …** for the action selected. Right-click → **End it
on this frame** works on any action, including old points converted to
actions, which have no type and are not listed as in progress.

To correct an action later, select it in the list and press `Enter` to jump to
it, then press `S` on its real first frame (and draw the start box again) or
`E` on its real last frame. `Ctrl+Z` undoes either. Right-clicking an action
offers the same, plus editing its type / species and jumping to its start or end
(`Enter` / `Shift`+`Enter` on the list row do the same). Old points converted to
actions (no type yet) are drawn past their start only while selected, so they do
not clutter every later frame.

**Individuals joining or leaving an interaction.** Go to the frame where it
happens, right-click the interaction (in the list, or its box on the frame) and
choose **Individual joins on this frame…** (then its species) or **Individual
leaves on this frame ▸** (then which one). The banner on the frame lists only the
individuals present at that moment, and hovering the action in the list shows
each individual with the frames it was in.

### The list on the right

Every annotation of the video, in time order: its type first (with its colour),
then the species, then when it happens — `hh:mm:ss (seconds)`, and for actions
the end and duration. Hovering a row shows its frame numbers. Move with `↑`/`↓`
and press `Enter` (or double-click) to jump there. The box above it filters to
apparitions, actions, or one action type.

### Old points files

Files made by earlier versions may have a `<video>_points.csv` (a species and a
frame per row). **Load CSVs** turns each point into an action with **no type
yet** (`?` in the list) and a small box around the point. Right-click → **Edit
action** to give it a type, and `S` / `E` to set its real start and end. If you
then overwrite that folder, the points file is renamed
`<video>_points_converted.csv` so it is not loaded twice.

## Controls

| Button / key | Action |
|---|---|
| **Open Video** | Choose the video file to annotate |
| **Load CSVs** | Re-import CSVs (opens in the video's folder) to continue or correct them |
| **Save CSVs** | Write the CSVs (`Ctrl+S`) |
| **Export video** | Write the video with the annotations drawn on it |
| **▶ Play / ⏸ Pause** | Start / stop playback (`Space`) |
| **« 5s** / **5s »** | Jump 5 seconds back / forward (`←` / `→`) |
| **−1f** / **+1f** | Step one frame back / forward (`Shift`+`←`/`→`, or `,` / `.`) |
| Progress bar | Click anywhere to jump there, or drag to scrub — like a web player. Playback carries on if it was running |
| **🔊 / 🔇** | Mute or unmute the video sound (`M`) |
| Speed box | 0.25× to 4× playback speed (sound follows) |
| **Apparition** | Box an animal on this frame (two clicks) |
| **Action** | Start an action: box where it starts, then its type and species |
| **In progress** panel | Actions not ended yet; click one, then **End …** (its colour) — or double-click it — to end it on the current frame |
| `E` | End an action on the current frame: the selected one, the only one in progress, or pick from a menu |
| `S` | Redraw the start box of the selected action on the current frame |
| `K` | Add (or redraw) an intermediate box of the selected action on the current frame |
| `Esc` | Disarm the tool / cancel a half-drawn box (an action waiting for its end stays open) |
| `Ctrl+Z` | Undo the last annotation or redrawn start / end |
| `Del` | Delete the box clicked in the boxes panel, else the annotation selected in the list |
| Right-click an annotation | Edit its species / type, redraw start / end, jump, or delete it |
| Right-click a Presence → *starts an action here* | Start an Approach, Consume… of that individual that reuses the Presence's boxes |
| `Enter` or double-click a list row | Jump to that annotation (`Shift`+`Enter`: an action's end) |
| `Ctrl` + mouse wheel | Zoom in/out on the frame (does not affect coordinates) |
| Bar between video and list | Drag it to make the list wider (the video shrinks to fit) or narrower; the width is remembered |

Keyboard shortcuts work whatever you clicked last — buttons and the progress bar
never keep the keyboard focus, so the arrow keys always move the video instead
of jumping between buttons.

## Output

Saving creates its own folder — you are never asked where to put the files, and
**nothing is overwritten unless you ask for it** (see *Load CSVs* below). Each
annotation session gets a folder named
after the video and the moment it was first saved:

```
VideoLabeler/
└── annotations/
    ├── dive01_20260729_114100/      ← Monday's session
    │   ├── dive01_video.csv
    │   ├── dive01_apparitions.csv
    │   ├── dive01_actions.csv
    │   └── dive01_action_boxes.csv
    └── dive01_20260730_092512/      ← Tuesday's session on the same video
        ├── dive01_video.csv
        ├── dive01_apparitions.csv
        ├── dive01_actions.csv
        └── dive01_action_boxes.csv
```

Saving repeatedly during one session updates the files in that session's folder.
A new folder is created when you restart the app or open another video.

After **Load CSVs**, the first save asks what to do: **Overwrite loaded CSVs**
writes back into the folder you loaded from (e.g. to correct someone else's
annotations next to the video), while **Save to new folder** (the default)
starts a new session folder and leaves the loaded files untouched. Later saves
go to the same place without asking again. If the loaded files also held rows of
other videos, the dialog warns that overwriting drops them. Overwriting files of
the earlier format (see below) moves them into an `old_format/` subfolder first.

`annotations/` sits next to `app.py` (it falls back to the video's own folder if
the app folder is read-only). `<video>` below is the video file name without its
extension.

Every position is a **frame** (0-based); to get seconds divide by the `fps` in
`<video>_video.csv`.

**`<video>_video.csv`** — the video the annotations belong to

```
video_name,fps,frames,width,height
dive01.mp4,29.97002997,133801,1920,1080
```

**`<video>_apparitions.csv`** — one row per apparition

```
frame,class_name,x,y,width,height
410,Turtle,120,64,255,190
```

**`<video>_actions.csv`** — one row per action

```
action_id,action,classes,start_frame,end_frame,join_frames,leave_frames
1,Interaction,Crab;Crab;Whelk,500,620,;;540,;580;
2,Presence,Crab,510,900,,
```

**`<video>_action_boxes.csv`** — every box drawn for each action, in time order

```
action_id,frame,x,y,width,height
1,500,300,120,180,140
1,560,350,100,175,145
1,620,420,160,170,150
2,510,310,130,90,70
```

Column meaning:

* `fps`, `frames`, `width`, `height` — frame rate, number of frames (empty if
  the container does not say) and resolution of the video.
* `frame` — 0-based frame index.
* `class_name` — the species of the apparition.
* `x`, `y`, `width`, `height` — a box: **`x` is the column** and **`y` the row**
  of its **top-left corner** (pixels from the left / top edge), in the video's
  original resolution. Zooming in the GUI never changes them.
* `action_id` — numbers the actions in time order; links an action to its boxes.
* `action` — the action type (empty for an old point not typed yet).
* `classes` — the species of every individual, joined by `;` (a species appears
  once per individual, so their number is how many took part).
* `start_frame` / `end_frame` — first and last frame of the action; `end_frame`
  is empty while the action is open (its end never marked).
* `join_frames` / `leave_frames` — only for individuals that joined an
  interaction late or left it early: the frame of each individual, in the order
  of `classes`, joined by `;`, empty for one that was there from the start / to
  the end. Both columns are empty for almost every action. In the example,
  the second crab leaves at frame 580 and the whelk joins at 540.
* `action_boxes.csv` — the action's start box (on `start_frame`), its
  intermediate boxes and its end box (on `end_frame`, if one was drawn). Between
  two consecutive boxes the animal is assumed to move linearly, so its box on
  any frame is interpolated from the two around it.

All files are always written, even if some have no rows beyond the header.

**Files of the earlier format** — `<video>_bboxes.csv`, an actions file with
boxes and times, `<video>_participants.csv` and `<video>_keyframes.csv` — are
still read by **Load CSVs**, and saved in the format above.

## Sound

The video's own audio track plays during playback, and **🔊 / 🔇** (or `M`)
mutes it. OpenCV decodes no audio at all, so the sound comes from Qt's
multimedia module playing the same file alongside the frames; while it plays it
acts as the master clock, and the picture follows it, dropping frames rather
than drifting out of sync.

`pip install PyQt6` ships that module (`PyQt6.QtMultimedia`, with a bundled
FFmpeg backend). If a particular Qt build lacks it, or the video has no audio
track, the app runs exactly as it otherwise would — just silently, with the
mute button disabled and a tooltip saying why.

**Install PyQt6 with pip, not with conda.** conda-forge's `pyqt6` / `qt6-main`
packages ship no multimedia module at all, so `conda install pyqt6` gives a
working but permanently silent app. Inside a conda environment, still use
`pip install -r requirements.txt`. To check what you have:

```bash
python -c "from PyQt6.QtMultimedia import QMediaPlayer; print('audio OK')"
```

## Notes

* Playback decodes frames on the fly with OpenCV. Very high-resolution videos
  may not reach real-time speed on a slow machine; with sound the picture drops
  frames to stay with the audio, without sound it simply plays a little slow.
  The frame counter stays exact either way, and stepping/scrubbing is
  unaffected.
* Some containers do not report their length. The app still plays and
  annotates them; only the slider and the total-duration readout are disabled.
* **Load CSVs** opens on the folder of the video you have open, since the
  annotations to review usually sit next to the video. Pick the folder holding
  the CSVs — or a folder of sessions such as `annotations/`, and the app loads
  the most recent session for the video you have open. Rows whose `video_name` belongs to another video are skipped
  and reported.
