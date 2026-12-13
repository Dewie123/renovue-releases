# Renovue: downloads

**See your renovation before it's built.**

Renovue is a Windows desktop app for planning the interior renovation of a home. Draw your floor plan to scale, choose real finishes from photos (paint, tiles, vinyl, cement, timber, stone…), add lighting, built-in carpentry, kitchens and bathrooms, and walk through an accurate 3D render of the finished home.

This repository only hosts the **installers** and the **update feeds** that installed copies of Renovue check. The source code is private.

---

## Contents

1. [What Renovue does (version 2.0.0)](#what-renovue-does-version-200)
2. [Which installer do I want?](#which-installer-do-i-want)
3. [System requirements](#system-requirements)
4. [Download](#download)
5. [Install, step by step](#install-step-by-step)
6. [Signing in](#signing-in)
7. [The "Windows protected your PC" warning](#the-windows-protected-your-pc-warning)
8. [Updates](#updates)
9. [Renovue and Renovue Test side by side](#renovue-and-renovue-test-side-by-side)
10. [Your projects and your data](#your-projects-and-your-data)
11. [Uninstall](#uninstall)
12. [Checking a download](#checking-a-download)
13. [Privacy](#privacy)
14. [Troubleshooting](#troubleshooting)
15. [Release history](#release-history)

---

## What Renovue does (version 2.0.0)

Everything in the app as of version 2.0.0.

### Drawing the plan

- **Walls to the millimetre** in five types (RC, lightweight, drywall, brick, glass), each marked existing, new or to be hacked.
- **Rooms** by clicking two corners, by dragging, or by typing a size such as `6000 x 4500`. A rectangular room's width and depth can be typed afterwards and the walls that meet it follow.
- **Doors, windows and openings**, exact wall face lengths, live rulers and dimensions, and a Measure tool.
- **Snap to the visible grid**, with Alt held for free placement.
- **Walls always join properly:** a wall drawn across another is split there, a room can be drawn inside another room, and a plan saved earlier with walls on top of each other is repaired when it is opened.
- **Open wall ends are ringed** while a room is not enclosed, which shows where the gap is.
- **Picking in a crowded spot:** the Select tool outlines and names what a click will pick, a second click reaches what lies underneath, and a short list shows everything at that spot.
- **Room names fit their rooms**, and a **compass** sets which way the home faces.

### 3D view

- **A real-time 3D view lit like a real room:** light bounces between surfaces, corners are softly shaded, polished stone, glass and metal reflect the room, and lit fittings glow.
- **Orbit, Top view and Fit**, ceilings on or off, and **Before / After / Changes** views of a renovation.
- **Walk** at eye height with W A S D or the arrow keys, with a you-are-here marker on the plan.
- **House tour:** the app walks you through every room by itself, through the real doorways, showing each room's name and floor area, with play, pause, back, forward and three paces.
- **Your own tour route:** move, add and remove the tour's stops on the plan and choose what the tour looks at from each one.
- **3D view quality:** High, Medium or Low, or Automatic, which measures the computer and picks.

### Daylight and camera

- **The Singapore sun path**, with a time of day slider from 5 am to 11 pm and quick picks (Morning, Noon, Afternoon, Sunset, Night).
- **Weather:** sunny, partly cloudy or overcast, with a sky and clouds outside the windows.
- **Sunlight through each window**, with the shadows of the frames. Heavy curtains block it and sheer curtains glow.
- **Camera settings:** brightness (automatic or fixed), colour style and white balance.

### Finishes and materials

- **Paint, tiles, vinyl, cement, timber, stone, laminate, wallpaper** and more, each swatch a picture of the real pattern.
- **About 40 tiles at their real sizes** with joints and grout. Mosaics are counted by the sheet they are sold on.
- **Make a material from a photo** of the real sample: straighten it, set its true size, white-balance it, and choose the joint pattern and grout.
- **Apply a finish** by dragging it onto the plan or the 3D view, or by selecting a surface and clicking the finish.
- **A whole room at once:** set every wall, the floor or the ceiling of a room in one step.
- **Used in this design** lists the finishes already on your surfaces. Materials can be duplicated and deleted.

### Doors and gates

- **About thirty door types** in five groups (Main door, Bedroom, Bathroom, Sliding, Special), each with its size, swing, leaf finish, frame type and finish, hardware and an optional price.
- **Gates** in seven types, with their own finish, hinge side, kick plate and digital lock plate.

### Carpentry, furniture and fittings

- **Built-in carpentry grouped by room:** entrance, living, kitchen, bedroom, study, wardrobes and storage, bathroom, service yard, appliances and whole home.
- **Every piece is adjustable:** typical HDB and condo sizes to start from, its own options (doors, drawers, handles, niches, LED strips), and a separate finish for each part.
- **Floor to ceiling:** tall carpentry reaches the ceiling and follows it, and carpentry backed onto a wall moves with that wall.
- **About 160 pieces of loose furniture:** seating, tables, beds, storage, rugs, lamps and fans, decor and plants.
- **Lamps give real light** and can be dimmed or switched off.
- **My carpentry** keeps your own versions of any piece.
- **Refuse chute**, drawn as on an HDB floor plan.
- **Wall features, false ceilings and coves, skirting** in four profiles, **curtains and blinds**, and window panes.

### Lighting and electrical

- **Light fittings:** downlights, spots, pendants, strips, tracks and cove lighting, with lumens, colour temperature, CRI and beam angle.
- **Fittings grouped by room** with a brightness guide per square metre. Each can be renamed, switched on or off, and deleted.
- **Electrical points:** sockets, switches, isolators, data and TV points with their heights, and switch-to-light links.

### Presets and compare

- **Presets:** one project holds several complete designs (Option A, Option B…), each with its own plan, finishes, carpentry, lights, time of day and weather.
- **Switch presets** with a click or Alt+1 to 9, and copy a layout change into other presets when you choose to.
- **Compare two presets** side by side or under a slider, as Plan + 3D, 3D or Plan, with the cameras linked and the lighting matched.
- **Four furnished sample homes** (2-room Flexi, 3-room, 4-room and 5-room HDB flats), each in a different interior style.

### Reference board

- **A floating window** for your floor plan, mood pictures and colour scheme: up to 24 pictures, with zoom, pan and an eyedropper that picks a colour out of a picture.
- **It stays out of the way:** it fades while you draw, and everything on it is saved in the project file.

### Exports

- **Shopping guide (PDF)** to take to the shops and to the contractor: finishes with quantities, doors, lighting and power points, and every piece of carpentry and furniture with a tag, a picture, its finishes, size, quantity and price.
- **Quantities and cost** (CSV), **electrical and lighting schedule** (CSV), **DXF plan** with furniture on its own layer, and a **PDF report**.

### The app

- **Sign-in** (from version 2.2.0): Renovue asks you to sign in, with Google or with a code sent to your email address. It is free for your own home. See [Signing in](#signing-in).
- **Guided tour** the first time the app is opened and each time you sign in (it can be switched off on the tour itself), replayable from the Help menu.
- **Dark and light themes**, and a window layout where nothing jumps when a panel opens.
- **`.reno` project files** with crash recovery, recent files, and **History** to preview and restore earlier versions.
- **Undo** for every step.
- **Automatic updates**, with a "What's new" list of the changes before you update.
- **Community** menu that opens r/Renovue on Reddit.

---

## Which installer do I want?

| | **Renovue** | **Renovue Test** |
|---|---|---|
| For | everyday use | trying the newest changes before they are released |
| File | `Renovue_Installer.exe` | `Renovue_Test_Installer.exe` |
| Where | the release marked **Latest** | the pre-release **test-latest** |
| Stability | released versions | may contain unfinished work |
| Updates to | new Renovue releases | every new test build |
| Looks like | normal icon | icon with an orange **TEST** band, **TEST** badge in the title bar |

If in doubt, use **Renovue**. Renovue Test is a separate app with its own data, so trying it can't harm your normal setup.

> **No full release yet?** If there is no release marked *Latest* on the [Releases page](../../releases), only the Test app is available for now.

---

## System requirements

| | Minimum |
|---|---|
| Operating system | Windows 10 or Windows 11, **64-bit** |
| Graphics | a GPU with **WebGPU** support: any reasonably recent NVIDIA, AMD or Intel graphics with up-to-date drivers. Integrated graphics works: Renovue measures the computer and lowers the 3D view quality by itself if it needs to (you can also set it in **Settings › 3D view quality**). A dedicated GPU gives the full lighting effects smoothly. |
| Memory | 8 GB RAM (16 GB recommended for large projects with many photo materials) |
| Disk | about 500 MB for the app, plus space for your projects |
| Screen | 1600 × 900 or larger recommended |
| Internet | for downloading, for signing in, and for update checks. Once signed in, Renovue works without internet for up to 14 days at a time. |
| Admin rights | **not needed**: Renovue installs for your Windows user only |

---

## Download

**Renovue Test (current test build):**
<https://github.com/Dewie123/renovue-releases/releases/download/test-latest/Renovue_Test_Installer.exe>

**Renovue (latest release):**
<https://github.com/Dewie123/renovue-releases/releases/latest/download/Renovue_Installer.exe>
(works once a full release has been published)

These links always point at the newest build. You can also open the [Releases page](../../releases), expand **Assets** under a release and click the `.exe`.

Only download the `.exe`. The `.yml` and `.blockmap` files next to it are for the app's automatic updater; you don't need them.

---

## Install, step by step

1. **Download** the installer (about 125 MB). Your browser may ask whether to keep the file: choose **Keep**.
2. **Run it** from your Downloads folder. If Windows shows *"Windows protected your PC"*, see [the next section](#the-windows-protected-your-pc-warning).
3. **Welcome:** click **Next**.
4. **Choose Install Location:** the default is `C:\Users\<you>\AppData\Local\Programs\Renovue` (or `…\Renovue Test`). Change it if you like, then **Install**.
5. **Installing:** a progress bar shows the files being installed (usually under a minute).
6. **Finish:** leave **Run Renovue** ticked and click **Finish**.

You'll get a **desktop shortcut** and a **Start menu** entry. The first start takes a few seconds while the 3D view sets up the graphics card. The 3D panel can show "0 fps" briefly; that's normal.

Installing the same app again (for example a newer installer) upgrades it in place and keeps your settings.

---

## Signing in

From version **2.2.0**, Renovue opens on a sign-in screen. Renovue is free for personal use, and an account is how that is kept.

1. Choose **Continue with Google** (Google opens in your browser, and you are brought back to Renovue) or **Continue with email** (type your address, then the 8-digit code that is emailed to you from `no-reply@renovue.dev`). There is no password either way.
2. The first time, answer **Who is this for?** and agree to the terms of use and privacy policy. **My own home** is free. **Work for clients** is not open: designing or building for other people needs a commercial licence, which you ask for by writing to support@renovue.dev.
3. Renovue opens, and the guided tour plays. Untick *Show this tour each time I sign in* on the tour if you do not want it again.

You stay signed in on that PC. The **profile button** at the top right shows who is signed in and has **Sign out** and **Delete account**.

- **Without internet:** once signed in, Renovue works offline for up to 14 days, then asks for a connection once to check your account.
- **Your projects are not part of your account.** They are files on your PC. Signing out, or deleting your account, does not touch them.
- **Updating from 2.1.0 or earlier:** the first start after the update shows the sign-in screen. Your projects, recent files and settings are all still there once you are in.

---

## The "Windows protected your PC" warning

Renovue's installers are **not code-signed**. Signing requires a paid certificate, which this personal project doesn't use. Because of that, Microsoft Defender SmartScreen may show:

> **Windows protected your PC**
> Microsoft Defender SmartScreen prevented an unrecognised app from starting.

To continue:

1. Click **More info**.
2. Check that the app name is `Renovue_Installer.exe` / `Renovue_Test_Installer.exe`.
3. Click **Run anyway**.

Only do this for files downloaded from **this repository** (`github.com/Dewie123/renovue-releases`). To be extra sure the file is genuine, compare its checksum ([Checking a download](#checking-a-download)).

---

## Updates

You don't need to download new versions by hand. Installed apps **update themselves**:

1. About 8 seconds after you start the app, and every 4 hours while it's open, it checks this repository for a newer version.
   - Renovue checks the release marked **Latest** (`latest.yml`).
   - Renovue Test checks the pre-release **test-latest** (`test.yml`).
2. A newer version **downloads in the background** while you keep working.
3. When it's ready, a notice appears at the bottom: **"Renovue X.Y.Z is ready to install · Restart now"**.
   - **Restart now:** Renovue keeps your work without asking (a saved project is saved to its file, and one you have not saved yet comes back exactly as you left it), then closes, installs the update (no wizard) and opens again.
   - **Ignore it:** the update installs automatically the next time you close Renovue.
4. **Help → About Renovue** shows your version, your channel (Production / Test) and the update status. **Help → Check for updates** checks immediately.
5. **What's new:** while an update is downloading or waiting, **Help → About Renovue** lists what was added, improved and fixed in it, for every version between yours and the new one, next to **Restart and update**. (This list arrived in version 1.9.11; an older copy updates without showing it, and shows it from then on.)

Updates never touch your project files, recent-files list or settings.

If an update fails (for example no internet), the app keeps working and tries again later. Details are written to `updates.log` in the app's data folder (see below).

---

## Renovue and Renovue Test side by side

Renovue and Renovue Test are **two separate apps**. You can install both at the same time:

| | Renovue | Renovue Test |
|---|---|---|
| Start menu / desktop | "Renovue" | "Renovue Test" |
| Program folder | `%LOCALAPPDATA%\Programs\Renovue` | `%LOCALAPPDATA%\Programs\Renovue Test` |
| Settings, recent files, crash recovery | `%APPDATA%\Renovue` | `%APPDATA%\Renovue Test` |
| Opens `.reno` files on double-click | **yes** | no (use *File → Open*) |

Both can open the same `.reno` project files. One caution: if **Renovue Test** saves a project in a newer file format, an older **Renovue** will say *"saved by a newer version, update the app"* rather than open it. Nothing is damaged; update Renovue or keep using Test for that file.

---

## Your projects and your data

- **Projects** are `.reno` files, saved wherever you choose (*File → Save*, `Ctrl+S`). A `.reno` file contains the plan, all finishes including your material photos, presets, the reference board and a preview thumbnail: one file to copy, back up or email.
- **Safe saving:** each save writes a temporary file first and keeps the previous version next to it as `YourProject.reno.bak`.
- **Crash recovery:** every 30 seconds Renovue keeps a recovery copy of your work in its data folder. If the app closes unexpectedly, the next start offers **Restore unsaved work?**.
- **Recent files:** *File → Recent* and the Windows jump list.
- Back up your `.reno` files like any other documents. The app's data folder holds only settings and recovery copies.

---

## Uninstall

**Settings → Apps → Installed apps → Renovue (or Renovue Test) → Uninstall**, or *Control Panel → Programs and Features*.

Uninstalling removes the program but **keeps** your projects (they're your files) and the app's data folder (settings, recent files, recovery copy). For a completely clean removal, also delete:

- `%APPDATA%\Renovue` (or `%APPDATA%\Renovue Test`)
- `%LOCALAPPDATA%\renovue-updater` (or `%LOCALAPPDATA%\renovue-test-updater`)

(Paste these into the File Explorer address bar.)

---

## Checking a download

Each release includes a `.yml` file (`latest.yml` or `test.yml`) with the installer's **SHA-512** checksum (base64), the same value the updater uses to verify downloads. To check a file you downloaded, run in PowerShell:

```powershell
$f = "$env:USERPROFILE\Downloads\Renovue_Installer.exe"   # or Renovue_Test_Installer.exe
[Convert]::ToBase64String([Security.Cryptography.SHA512]::Create().ComputeHash([IO.File]::ReadAllBytes($f)))
```

The output must match the `sha512:` line in the release's `.yml`.

---

## Privacy

- **Your projects and photos stay on your computer.** Nothing about your floor plans, designs, materials or pictures is sent anywhere.
- Renovue has **no advertising, no telemetry and no analytics**.
- From version 2.2.0 Renovue has **accounts**. An account holds your email address, your name if you sign in with Google, how you signed in, the dates you joined and were last checked, your plan, your answer to "Who is this for?", the terms you accepted, and a random identifier for each PC you use. It is kept on Amazon Web Services in Singapore and is used only to run your account and apply the licence. You can delete it from the profile button in the app.
- The network requests Renovue makes are **signing in and checking your account** (`auth.renovue.dev`, `api.renovue.dev`, and Google if you choose it) and **update checks and update downloads** from `github.com/Dewie123/renovue-releases` (standard GitHub release downloads; GitHub sees an ordinary download request).
- The full policy is at [renovue.dev/privacy.html](https://renovue.dev/privacy.html), and the terms of use at [renovue.dev/terms.html](https://renovue.dev/terms.html).

---

## Troubleshooting

| Problem | What to do |
|---|---|
| *"Windows protected your PC"* | See [above](#the-windows-protected-your-pc-warning): **More info → Run anyway**. |
| The download is blocked by the browser | Choose **Keep** / **Keep anyway** in the browser's downloads list. |
| The 3D view stays black or shows an error | Update your graphics driver from NVIDIA / AMD / Intel. Make sure Windows is up to date. |
| The 3D view is slow | Open **Settings › 3D view quality** and choose **Medium** or **Low** (*Automatic* normally does this for you a few seconds after a home is on screen). Close other GPU-heavy apps; on laptops, plug in and use the dedicated GPU. |
| The sign-in code does not arrive | Check the spam folder for an email from `no-reply@renovue.dev`, then choose **Send a new code**. Only the newest code works. |
| Google does not bring me back to Renovue | Leave Renovue open while you sign in, and finish in the browser tab that Renovue opened. Close any second copy of Renovue and try again. |
| *"Connect to the internet"* | Renovue has not been able to check your account for more than 14 days. Connect once and choose **Try again**. Your projects are untouched. |
| *"This account is suspended"* | Write to support@renovue.dev. |
| No update arrives | **Help → About** shows the status. Check your internet connection; see `updates.log` in `%APPDATA%\Renovue`. |
| *"Saved by a newer version of Renovue"* | The file was saved by a newer version (often Renovue Test). Update Renovue, or open it in Renovue Test. |
| Double-clicking a `.reno` opens nothing / the wrong app | Right-click the file → **Open with → Choose another app → Renovue**, tick *Always use this app*. |
| Lost work after a crash | Start Renovue again and choose **Restore** when asked. Also look for `YourProject.reno.bak` next to your file. |

---

## Release history

See the [Releases page](../../releases). Each release lists its changes.

Since version **1.0.0**, every build, Renovue and Renovue Test alike, is numbered **`vX.Y.Z`** with no suffix:

| Change | Number that goes up | Example |
|---|---|---|
| Small changes and fixes | the last | 1.0.0 → 1.0.1 |
| Large changes and new features | the middle | 1.0.1 → 1.1.0 |
| A new major version | the first | 1.4.2 → 2.0.0 (decided by the developer) |

### What changed in 2.2.0

- **Renovue now asks you to sign in**, with Google or with a code sent to your email. It is free for your own home, you sign in once on each PC, and your projects stay on your PC as before. See [Signing in](#signing-in).
- After signing in, Renovue works **without internet for up to 14 days** at a time.
- A **profile button** at the top right shows who is signed in, where you can sign out or delete your account.
- The **tour plays each time you sign in**; untick *Show this tour each time I sign in* on the tour to stop that, and Help has the switch to bring it back.

### What changed in 2.0.0

The second major version. It brings to Renovue everything tried in Renovue Test since 1.7.3.

New:

- **House tour.** A button beside Walk in the 3D view walks you through the whole home by itself, room by room, through the real doorways. It shows each room's name and floor area, and has play, pause, back, forward, three paces and a bar of the whole tour to jump along.
- **Your own tour route.** Route, beside House tour, shows the tour's stops as numbered dots on the plan. Drag a dot to move a stop, double-click the plan to add one, and turn the view cone to choose what the tour looks at.
- **A door library.** About thirty doors fitted in Singapore homes, in five groups (Main door, Bedroom, Bathroom, Sliding and Special), each with its own properties: type, size, swing, leaf finish, frame type and finish, hardware and an optional price.
- **Gates.** Switch on a gate for any door and choose from seven types, with its own hinge side and finish, a kick plate and a digital lock plate.
- **Shopping guide.** **File › Export shopping guide (PDF)** makes a document to take to the shops and to your contractor: the finishes with their quantities, the doors, the lighting and power points, and every piece of carpentry and furniture with a tag, a small picture, its finishes, size, quantity and price.
- **Prices.** Carpentry and furniture can each carry a price in S$, which the shopping guide adds up.
- **45 more pieces of carpentry**, grouped in the order you walk through a home: Entrance, Living, Kitchen, Bedroom, Study, Bathroom, Service yard and Whole home.
- **About 40 tiles** at their real sizes with joints, where there were 4, and **mosaics counted by the sheet**.
- **Rooms by size.** The Room tool draws by clicking or dragging and takes a typed size; a rectangular room's width and depth can be typed in its properties.
- **A whole room at once.** Walls finish sets every wall of a room in one step, and the floor and ceiling finish can be chosen there too.
- **Floor to ceiling carpentry**, and carpentry that moves with the wall it is backed onto.
- **Fit** in the 3D view, a **you-are-here** dot on the plan while walking, and the **Camera menu** in the compare view.
- **What's new.** When an update is waiting, Help › About lists what was added, improved and fixed in it.

Improved:

- **Compare** takes exactly two presets, opens both looking straight down on the home, lights them alike, draws the two plans at one scale, and covers each side with the preset's picture while it loads.
- **New preset** makes a copy in one step, and the Presets panel is laid out afresh.
- **Nothing jumps** when a panel opens or something is selected, and every properties form lines up the same way.
- **Carpentry and Materials categories start folded**, with a Carpentry / Furniture switch and *Used in this design* at the top of Materials.
- **Walls:** clicking a wall in the plan picks the face on the side you clicked, named by the room it looks into, and Materials lists only the finishes that suit what is selected.
- **Walk** starts in a clear spot at eye height, moves at a walking pace and remembers where you last stood.
- **Picking things in a crowded plan** is easier: the Select tool shows what a click will pick, and a second click reaches what lies underneath.
- **Restart and update** keeps your work without asking.
- **Render photo has been removed.** The live 3D view, with its daylight and camera settings, is now the one picture of your design.

Fixed:

- A new empty project is really empty.
- Tile and stone are offered for skirting again.
- Ceilings stay on in both compare panes while walking.

Projects saved with earlier versions open as before.

### What changed in 1.5.4 (Renovue Test)

A refuse chute for your plan.

- **Carpentry has a new section, Others, with a Refuse chute.** Open **Carpentry**, find **Others** (or type "refuse" in the search box), click **Refuse chute**, then click in the plan where it stands, usually a corner of the kitchen or service yard. In the plan it is drawn the way HDB floor plans draw it: a square crossed corner to corner with the words REFUSE CHUTE, and a small box for the hopper. In 3D it is a shaft from floor to ceiling with a stainless steel hopper door.
- **You can set it up to match your flat:** the size of the shaft, which face the hopper is on (front, left, right, or none), how high the hopper is, and the wall finish of the shaft. It is not counted in the carpentry quantities, because it is part of the building.

### What changed in 1.5.3 (Renovue Test)

A fix for naming rooms.

- **The Name tool works.** Before, choosing **Name** and clicking in the plan did nothing in the installed app. Now a box opens in the plan where you clicked: type the room's name (or pick one from the list, such as Kitchen or Master bedroom) and press Enter. Press Esc to cancel.
- **Clicking a room that already has a name renames it.** A room drawn with the Room tool starts out called "Room"; click inside it with Name to give it its real name. Before, this would have put a second name on top of the first.

### What changed in 1.5.2 (Renovue Test)

A fix for the 3D view turning white while you draw.

- **The 3D view no longer burns out to a white shape when you draw rooms in an empty project.** Rooms that have no window and no lamp yet have no light of their own, and the automatic brightness kept turning itself up after every wall you drew, until the whole home was plain white. The brightness now has a limit, and a room with no light of its own is shown under a plain, even work light so you can see its floor and walls while you are still drawing. As soon as the room has a window or a lamp, the work light fades out and the room is lit by its own light, as before. Furnished homes, including the four sample homes, look exactly as they did.
- **The Walk button no longer stays lit after you press Top.** Before, Walk stayed highlighted over the top view and the next click on it did nothing.

### What changed in 1.5.0 (Renovue Test)

Four furnished sample homes. The single sample flat is gone; the app now opens on four complete homes, so you can see what a finished renovation looks like in four different styles before drawing a line of your own.

- **Four homes, four styles, four HDB flat types.** Open **Presets** on the left rail and click one:
  - **Modern Organic** in a 4-room flat: a travertine wall, natural oak, a curved bouclé sofa, jute, cane chairs, olive trees, in low afternoon sun.
  - **Contemporary Luxury** in a 5-room flat: backlit honey onyx, a marble floor, walnut, black lacquer and brass, a velvet sofa, cove lighting round the ceiling, just after sunset.
  - **Warm Modern Vintage** in a 3-room flat: walnut panelling under olive paint, herringbone oak, an emerald velvet sofa, a Persian rug, a ceiling fan, in the early evening.
  - **Wabi-sabi Japandi** in a 2-room Flexi flat: limewash walls, a microcement floor, pale ash, paper lights, timber beams, a shoji screen, on a soft morning.
- **Every room is done**, not only the living room: kitchen with hob, hood, sink and fridge, service yard, bathrooms, bedrooms with wardrobes, a study, the household shelter, curtains, lights, switches and sockets.
- **The plan matches the home.** Each home has its full 2D plan beside the 3D view: rooms named with their areas, doors, windows, furniture, lights and power points. Layouts follow real HDB flats of each type (household shelter beside the main door, bedrooms in a row along the window wall, kitchen off the dining area).
- **Each home has its own time of day and weather**, and its own picture in the Presets panel. Clicking a home takes the 3D view to a good spot inside it.
- **They are yours to change.** Move the furniture, repaint, try a different floor, render a photo. **File ▸ Open sample homes** brings back the originals at any time.
- **Compare** (in Presets) shows the four side by side. Because they are different homes in different light, each is now shown at its own brightness; options of the same home are still compared at one shared brightness, as before.

Fixed in this version:

- A thin bright line where some walls met the ceiling on sunny days.
- Mirrors and taps in bathrooms looked black in the 3D view; they now reflect the room.

Good to know: the sample homes are much fuller than the old sample flat, so the 3D view works harder. On a laptop without a separate graphics card, the app measures your computer and lowers the 3D quality by itself; you can also choose *Low* yourself under **Settings ▸ 3D view quality** if moving around feels slow.

Projects saved with earlier versions open as before.

### What changed in 1.4.0 (Renovue Test)

Render photo. The 3D view can now be turned into a photo-realistic picture of your home.

- **Render ▸ Render photo…** takes a photo from exactly where the 3D view is looking, at the time of day, weather and lighting you have set. The live 3D view is quick and approximate; a photo follows the light as it really travels, so daylight fades as it gets further from the window, lamps and LED strips light what is near them, shadows are soft, the floor's colour warms the walls a little, and glass and polished stone reflect the room.
- **Nothing happens until you say so.** The dialog first asks for the **shape** (as the 3D view, wide, classic, square or tall), the **size** (from 1280 to 3840 pixels on the long side) and the **quality** (Draft, Good or Best), and tells you roughly how long it will take on your computer. The photo is made only when you press **Render photo**.
- **You can see how it is going.** The picture forms in front of you, with a **progress bar and the time left**. **Cancel** stops it at any moment. Closing the window while a photo is being made asks first, so a slip of the mouse does not throw away the work.
- **Brightness without waiting.** Under the finished photo there is a Brightness slider. It re-exposes the photo straight away; nothing is rendered again.
- **Download** saves the photo as a PNG wherever you choose.
- **Your photos stay with the project.** Every photo is kept inside your `.reno` file (up to 30, newest first). Open **Render ▸ Photos** to look at them again, download them or delete them. They are not tied to a preset, so switching presets keeps them, and Undo never removes a photo.
- **If your computer cannot do it**, the app says so in plain words and offers to keep a picture of the live 3D view instead.

How long does a photo take? On a desktop computer with a recent graphics card, about half a minute for a 1920-pixel photo at *Good* quality, and a few seconds for a small *Draft*. A laptop without a separate graphics card takes several times longer; start with *Small* and *Draft* to see. Larger sizes and *Best* quality take the longest.

Good to know: in a daytime photo the view out of the window is bright white, as it is in a real interior photograph exposed for the room. A photo taken from above the ceiling leaves the roof off, like the live view.

Projects saved with earlier versions open as before.

### What changed in 1.3.0 (Renovue Test)

Furniture. You can now furnish your home, not only build it.

- **About 160 pieces, ready to place.** Open **Carpentry** on the left rail and scroll past the carpentry: *Seating*, *Tables*, *Beds*, *Storage & display*, *Rugs & cushions*, *Lamps & fans*, *Decor* and *Plants*. Each tile is a small picture of the real piece. Click one, then click in the plan.
  - Sofas (straight, curved, low platform, L-shaped, buttoned leather), armchairs, dining chairs, benches, stools and poufs.
  - Coffee, side, dining and console tables; nightstands; beds with pillows and a throw.
  - Sideboards, bookshelves with books on them, lit display cabinets.
  - Rugs (wool, jute, tatami, ribbed, Berber, Persian) and cushions.
  - Table, floor, pendant and wall lamps; ceiling fans.
  - Vases with branches or flowers, books, sculptures, framed artwork in ten styles, mirrors, a television, folding screens.
  - Plants: olive tree, fiddle-leaf fig, palm, monstera, snake plant, fern, bonsai and more.
- **Lamps light the room.** A lamp from the catalogue gives real light, at its own brightness and warmth, and its shade glows. Select it to switch it off, dim it or change its colour temperature. Try *Night* in the Camera menu with a few lamps on.
- **Make each piece yours.** Select a piece to change its size, its shape (a sofa can become curved or L-shaped, a table round) and the finish of every part. *Save to My carpentry* keeps your version for next time. Furniture turns in 15° steps.
- **Furniture stays where you put it.** Chairs, tables, rugs, lamps and plants do not jump to the nearest wall. Sofas, beds, sideboards and things that hang on a wall still back onto one.
- **About 65 new finishes** in Materials: bouclé, linen, velvet and leather; jute and rugs; cane; solid oak, walnut, ash and teak; white, black, brown and green marble; onyx; travertine; limewash and Venetian plaster; bronze; tinted glass; paper; ceramics. Fabric now has the soft sheen of real cloth.
- **The plan reads like a furnished drawing.** Every piece is drawn from above in its true shape: round tables are circles, a curved sofa is a crescent, rugs sit under the furniture, pendants and fans are dashed.
- **Exports.** In the DXF plan, furniture is on its own layer (`FURNITURE`) so a contractor can switch it off. It is not counted as carpentry.
- Fixed: a thin bright line along the top of a wall in sunlight.

Projects saved with earlier versions open as before, and the new finishes are added to them.

Good to know: the first time you add a lamp to a home, the 3D view pauses for a few seconds while it works out the new lighting. After that, moving or dimming lamps is immediate.

### What changed in 1.2.0 (Renovue Test)

Daylight. The 3D view now shows your home at any time of day.

- **Sun and sky.** The sun moves across the sky as it does in Singapore: up in the east about 7 am, nearly overhead at 1 pm, down in the west about 7:10 pm. It throws a patch of sunlight through each window, with the shadows of the window frame, and that patch lights up the ceiling and walls around it. Towards sunset the light turns warm.
- **Time of day.** Open **Camera** on the 3D view's bar: drag the time slider (5 am to 11 pm) or pick *Morning*, *Noon*, *Afternoon*, *Sunset* or *Night*. At night the home is lit by its light fittings, as before.
- **Weather.** *Sunny*, *Partly cloudy* (softer sun) or *Overcast* (no direct sun, even light).
- **Which way your home faces.** A **compass** sits at the bottom-right of the plan. Drag its needle to where north is and the sun follows: an east-facing living room gets morning sun, a west-facing one gets the afternoon. Double-click it to put north back at the top. The small sun on the compass shows where the sun is at the time you chose.
- **Each preset keeps its own time and weather**, so you can compare a morning look with an evening one.
- **Curtains matter.** Heavy curtains and blinds block the sun; sheer curtains glow.
- **A view outside.** Windows show a sky with clouds instead of a blank.
- **A new plan is lit straight away.** Draw a room, add a window, and the 3D view already has daylight; you do not need to place light fittings first.
- **Faster edits.** Changing a finish updates the 3D view in about half the time.
- Fixed: opening a project saved with an earlier version could add an extra preset named *… (unsaved changes)* that you had not made. It no longer does.

Projects saved with earlier versions open as before. They start at 10 am on a sunny day with north at the top of the plan; set the compass to match your home.

### What changed in 1.1.0 (Renovue Test)

The live 3D view is lit like a real room.

- **Bounce light and soft shading.** Light reflects between surfaces and picks up a little of their colour; corners, and the undersides of cabinets, are softly shaded. Before, every unlit surface was the same flat grey.
- **White reads as white.** Brightness and colour balance are now measured from the room itself, the way a camera meters a scene, so white walls under warm lamps look white instead of grey or orange.
- **Reflections and glow.** Polished stone, glass, metal and lacquer reflect the room. Light fittings and LED strips look lit and glow a little.
- **A sky outside.** Windows and the front door look out on a sky instead of a checkerboard (a night sky in 1.1.0; daylight arrived in 1.2.0).
- **3D view quality** in the Settings menu: *Automatic* (measures your computer and picks), *High*, *Medium*, *Low*.
- **Skirting.** Click a skirting board in the 3D view to change its height, thickness, **profile** (square, bevelled, rounded, classic) and finish.
- **Doors** have a frame and architrave in the door's own finish instead of a thin black outline.
- **Timber floors** have a softer, more natural grain and no longer look striped.
- The *Bounce light* slider in the Camera settings is gone: bounce light is measured now.

Projects saved with earlier versions open as before.

Renovue and Renovue Test share one sequence: a test build gets the next number, and a Renovue release ships a version that was tested first, under the same number. Only the newest test build is kept here. Older builds were numbered `0.1.0` and `0.1.1-test.<date><time>`; installed copies of those update to 1.0.0 and later as usual.

---

© 2026 Dewie123. All rights reserved. Renovue is provided as-is, without warranty.
