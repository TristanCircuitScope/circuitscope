<p align="center">
  <a href="https://circuitscope.co.uk"><strong>CircuitScope</strong></a><br>
  <em>Point your camera at a circuit board, find every part, and fix it.</em>
</p>

<p align="center">
  <a href="https://circuitscope.co.uk">Website</a> ·
  <a href="https://circuitscope.co.uk/boards">Boards</a> ·
  <a href="https://circuitscope.co.uk/guides">Guides</a> ·
  <a href="https://circuitscope.co.uk/tools">Tools</a> ·
  <a href="https://circuitscope.co.uk/forums">Forums</a> ·
  <a href="../../issues/new/choose">Report a bug or suggest an idea</a>
</p>

---

**CircuitScope** is a free, community-built repair site for consoles, controllers, phones and other electronics.
It brings together board layouts, parts, error codes, repair guides and hands-on tools in one place,
so you can go from "it doesn't turn on" to the part that needs replacing.

> **About this repository:** this is CircuitScope's public home on GitHub — for news, the roadmap, and your
> bug reports and ideas. The site's source code is private and isn't published here.

## What you can do on CircuitScope

### 🔍 Find the board and every part on it
- **Board database** — consoles, controllers, dev boards and more, with photos, specs and every component listed.
- **Board viewer** — open a board's layout like a boardview tool: search parts and nets, flip sides, measure in mm, see pin numbers, tracks and vias, follow a signal through resistors and fuses, compare the nets two parts share, and view it in 3D.
- **Boardview viewer for your own files** — open your own BRD, KiCad, Eagle, Altium, IPC-2581, EasyEDA or other board file in the same viewer. Nothing is kept on the site.
- **AR viewer** — point your phone's camera at a board and see the parts labelled on it.
- **Community readings** — diode-mode, voltage and resistance readings on each net, confirmed by other members, plus notes pinned to the board.
- **Repair sessions** — log your readings pin by pin against the expected values (green, yellow or red), connect a Bluetooth or USB multimeter, follow a test plan, find shorts, and save it all to your repair log to carry on later.
- **Shared repairs** — photo repair logs members share under a board, showing where they measured and what they found.
- **Free open-hardware boards** — open-source boards (Nintendo 64, Game Boy cartridges, SNES controllers, SummerCart64, SparkFun RedBoard) with full board views, credited to their makers.

### 🧩 Know what each part is — and where to get one
- **Component pages** with values, packages, pinouts and datasheets.
- **Part numbers by value** — find real, buyable parts for unnamed resistors and capacitors from their value and size.
- **Where to buy** links to parts shops.
- **Part identifier** — photograph a part and CircuitScope reads its markings, decodes resistor bands and SMD, capacitor, fuse and RAM codes, measures its package and matches it to parts in the database.
- **Component guide** — every kind of part on a board (resistors, capacitors, diodes, MOSFETs, regulators, chips,
  memory, fuses and more): the types it comes in, how to identify it, how to test it and how it fails, all searchable.
- **PCB types guide** — the kinds of circuit board and the parts of a board, and where you'll find each.

### 🛠️ Fix it
- **Fault finders** — answer a few questions about the fault (PS5 won't turn on, PS4 blue light, Xbox 360 red ring, controller drift and more) and reach the likely cause, the parts to check and the right tool.
- **Error codes & troubleshooting** — look up a console's error code and see what it means, known fixes and the parts involved.
- **Model number lookup** — type or photograph a console's model number to see exactly which version it is and which boards match.
- **Repair guides** — step-by-step guides written by the community, with "this fixed it for me" feedback.
- **Forums and chat** — ask the community, share a fix, help someone else.

### 🧰 Tools in your browser
All free, and most need no account — sign in only to save your results.

- **Console error readers** — read the error log of a PS5, PS4 or PS3, or the POST codes of an Xbox One / Series or Xbox 360, straight from your browser through a USB serial adapter. Wiring diagrams, the most serious codes first, and a copy or download of the results.
- **Meter reading checker** — type your multimeter readings for a part and see which are normal, off, shorted or open.
- **NOR / NAND dump checker** — check a PS3, PS4, Xbox 360 or PC BIOS flash dump for blank areas, stuck bits and byte-swapping, and compare reads. Runs in your browser and never decrypts anything.
- **Part identifier** — up to 3 photos of a part; reads markings (even etched chip codes), decodes codes and colour bands, measures it against a ruler or coin, and matches it to your board's parts. Runs in your browser — no AI services.
- **USB microscope viewer** — zoom, freeze, measure in millimetres and take snapshots with a USB microscope.
- **Controller tester** — test sticks (drift and circularity), buttons, triggers, touchpad, gyro and more for PlayStation, Xbox and Nintendo controllers, plus wheels, flight sticks, guitars and drums. DualSense firmware, speaker and microphone checks. Nothing to install.
- **Screen, keyboard, touch and sound testers** — dead pixels, backlight bleed, key rollover and chatter, touch coverage, speakers and microphone.
- **Electronics calculators** — Ohm's law, voltage divider, LED resistor, battery run time, trace width, wire drop and standard resistor values.
- **Photo repair log** — a quick repair session from your own photos: tap where you measured, log the reading, mark parts with pins, squares or circles, and share it under the board.
- **Repair flip finder** — broken devices for sale on eBay, with the likely fault, parts cost, what working ones sell for, bid advice and the rough profit, worked out with your own numbers. Spots job lots, listings with options and listings in other European languages, and keeps a record of your flips.
- **Repair log** — keep your test results and repairs in one place. Tools opened beside the board viewer add their results to the same repair job.

### ♻️ Donor parts
Offer the parts from a dead device to someone who needs them, or ask for the part you're missing.

## Screenshots

<p align="center">
  <img src="docs/screenshots/board-viewer.jpg" width="49%" alt="Board viewer: a PS5 board with a chip picked and its pins and nets listed">
  <img src="docs/screenshots/board-viewer-3d.jpg" width="49%" alt="Board viewer in 3D: a Nintendo Switch Lite board">
  <img src="docs/screenshots/troubleshooting.jpg" width="49%" alt="Error code page with the known fix and guides">
  <img src="docs/screenshots/controller-tester.jpg" width="49%" alt="Controller tester set up for a DualSense">
</p>
<p align="center">
  <img src="docs/screenshots/flip-finder.jpg" width="98%" alt="Repair flip finder: broken PS5s on eBay with the likely fault, parts cost and rough profit">
</p>
<p align="center">
  <img src="docs/screenshots/part-identifier.jpg" width="98%" alt="Part identifier reading the markings on a chip (sample photo)">
</p>
<p align="center">
  <img src="docs/screenshots/fault-finder.jpg" width="49%" alt="Fault finder: PS5 won't turn on, at a likely cause">
  <img src="docs/screenshots/uart-reader.jpg" width="49%" alt="PS5 UART error reader with the codes most serious first (simulated console)">
</p>
<p align="center"><sub>eBay sellers' names and photos are blurred.</sub></p>

## Get involved

| You want to… | Do this |
|---|---|
| Report something that's broken | [Open a bug report](../../issues/new?template=bug_report.yml) |
| Suggest a feature or improvement | [Suggest an idea](../../issues/new?template=feature_request.yml) |
| Tell us the flip finder read a listing wrong | [Report a flip finder misread](../../issues/new?template=flip_finder_misread.yml) |
| Ask a repair question | Use the [forums](https://circuitscope.co.uk/forums) — the community answers there |
| Report a security problem | Please **don't** open an issue — see [SECURITY.md](SECURITY.md) |
| Add a board, guide, fix or error code | Sign up on [circuitscope.co.uk](https://circuitscope.co.uk) and contribute on the site |

See what's changed in [CHANGELOG.md](CHANGELOG.md) and what's planned in [ROADMAP.md](ROADMAP.md).

## Thanks

CircuitScope's tools build on knowledge shared openly by the repair and console research community, including
[TheCod3r's PS5 NOR Modifier](https://github.com/TheCod3rYouTube/PS5NorModifier),
[psdevwiki](https://www.psdevwiki.com/),
[db260179/ps3syscon](https://github.com/db260179/ps3syscon),
[go-ps3syscon](https://github.com/MrYadro/go-ps3syscon),
the [Xbox One Research Project](https://xboxoneresearch.github.io/wiki/hardware/post/) ([PicoDurangoPOST](https://github.com/xboxoneresearch/PicoDurangoPOST), [XboxPostcodeMonitor](https://github.com/xboxoneresearch/XboxPostcodeMonitor), [errorcodes](https://github.com/xboxoneresearch/errorcodes)),
[free60](https://free60.org/POST/),
[POSTduino](https://github.com/DrSchottky/POSTduino),
[Nielk1's DualSense trigger effects](https://gist.github.com/Nielk1/6d54cc2c00d2201ccb8c2720ad7538db),
the Linux kernel's [hid-playstation](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-playstation.c), [hid-sony](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-sony.c) and [hid-nintendo](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-nintendo.c) drivers,
[dekuNukem's Nintendo Switch reverse engineering notes](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering),
[DualShock Tools](https://github.com/dualshock-tools/dualshock-tools.github.io),
[OpenBoardView](https://github.com/OpenBoardView/OpenBoardView),
board file formats documented by [IPC-2581](https://www.ipc2581.com) and [EasyEDA](https://docs.easyeda.com/en/DocumentFormat/EasyEDA-Format-Standard/), with test boards from [KiCad's samples](https://github.com/KiCad/kicad-source-mirror/tree/master/qa/data/pcbnew/plugins),
free open-hardware boards from [OpenSFC](https://github.com/starlightk7/OpenSFC), [n64-kicad](https://github.com/nterry/n64-kicad), [SummerCart64](https://github.com/Polprzewodnikowy/SummerCart64), [gb-hardware](https://github.com/Gekkio/gb-hardware) and [SparkFun RedBoard](https://github.com/sparkfun/RedBoard),
NOR and NAND layouts from [psdevwiki](https://www.psdevwiki.com/ps3/Flash) and [Free60](https://free60.org/Hardware/Console/NAND/),
multimeter protocols from [DeanCording/owonb35](https://github.com/DeanCording/owonb35), [inflex/owon-b35](https://github.com/inflex/owon-b35), [ludwich66/Bluetooth-DMM](https://github.com/ludwich66/Bluetooth-DMM), [bendtherules' Bluetooth DMM decoder](https://gist.github.com/bendtherules/4500b2c02ef6bc2f236828ed22af8844), [mwuertinger/ut61ep](https://github.com/mwuertinger/ut61ep), [sigrok](https://sigrok.org/wiki/UNI-T_UT61E) and [Bo-M/ut61e_py](https://github.com/Bo-M/ut61e_py),
[AngleSharp](https://github.com/AngleSharp/AngleSharp),
text recognition by [Tesseract.js](https://github.com/naptha/tesseract.js) with [tessdata](https://github.com/tesseract-ocr/tessdata_best) and [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)'s PP-OCRv4 models (ONNX versions from [gutenye/ocr](https://github.com/gutenye/ocr)) running in [ONNX Runtime Web](https://github.com/microsoft/onnxruntime),
[WiiBrew](https://wiibrew.org/), [DB-IP](https://db-ip.com) (IP geolocation by DB-IP) and [repair.wiki](https://repair.wiki/).
Each tool on the site credits its sources on the page.

---

© CircuitScope. All rights reserved. The text and images in this repository may not be reused without permission.
