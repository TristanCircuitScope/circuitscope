# What's new on CircuitScope

Highlights of what's changed on [circuitscope.co.uk](https://circuitscope.co.uk), newest first.

## December 2026

### Smart plugs, a soldering iron, a thermal camera, ODB++ and Gerber files
- **Smart plugs on the [power supply page](https://circuitscope.co.uk/tools/power)** — the power a whole device draws
  from the wall, from any plug in your **Home Assistant** or a **Shelly** plug over Bluetooth, and switching it off and
  on from the page. Repair Bench adds Shelly and Tasmota plugs on your own network.
- **Test runs** — the page switches your supply or plug off and on as many times as you like and records every start,
  so a console that fails one start in ten shows up. Download the results as a spreadsheet.
- **More meters** — ATORCH UD18, UD24 and J7-C USB testers, DL24 loads and AC power meters over Bluetooth, RuiDeng
  UM24C, UM25C and UM34C USB testers, and the **DER EE DE-5000** LCR / ESR meter on the
  [multimeter page](https://circuitscope.co.uk/tools/meter).
- **[Soldering iron](https://circuitscope.co.uk/tools/iron)** — a Pinecil V2 over Bluetooth: tip temperature, power and
  input voltage live and graphed, and setting the temperature from the page.
- **[Thermal camera](https://circuitscope.co.uk/tools/thermal)** — plug in a USB thermal camera such as a Topdon TC001
  or InfiRay P2 Pro, power the board, and find the part that gets hot first. Temperatures show for cameras that send them.
- **More board files** — the [boardview viewer](https://circuitscope.co.uk/tools/boardview) now opens **ODB++** jobs
  (.tgz or zipped) and **Gerber X2 / X3** files that carry part and net details.
- **Expected readings from OpenBoardData** — load an [OpenBoardData](https://openboarddata.org) (.obdata) file in the
  boardview viewer to see known-good diode, voltage and resistance values on each net, with your own readings marked
  green, amber or red against them.
- **Several boards in one device** — a console's mainboard, power supply and other boards now show together on each
  board page, and the board viewer can switch between them.
- **Xbox One S rail checks** — a new guide with the standby rails and the three power stages, and what to check or
  replace when each one is missing.
- Search engines are steered away from the thousands of near-empty part pages a boardview import makes, so they spend
  their visits on the pages worth finding.
- **Support CircuitScope** — a Ko-fi link on the About page and the Repair Bench page, if you'd like to help keep it free.

### CircuitScope OBS Repair Bench: a free Windows app for repairers
- **[CircuitScope OBS Repair Bench](../../../circuitscope-repair-bench)** — a separate app that runs on your own PC, works offline
  and needs no account to use. Free, and open source under the GPL version 3: download it or read the code on GitHub.
- **Repairs kept on your PC** — customers, devices, faults, work, parts, charges, readings and photos in its own
  database, with a folder for each repair.
- **CircuitScope's bench tools in one place** — multimeter, power supply and amp meter, oscilloscope, controller
  tester, console error readers, flash chip programmer, dump checker and microscope, with results saved to the open
  repair. New in the app: **eMMC backup and write** through a USB reader.
- **Made for OBS** — repair ticket, status bar and "be right back" overlays in your own colours, fonts and wording,
  Twitch and YouTube chat, subscriber counters, goals and alerts in the same style, a dock inside OBS, and
  screenshots with or without the overlays saved to the repair.
- **Style it inside OBS** — drag the ticket, bar, logo and extras into place on a live preview, with gradients,
  background pictures, undo and saved looks.
- **Templates to start from** — 27 built-in looks and 8 layouts, 17 background patterns or your own, borders and glow.
- **Easy for everyone to use** — light and dark mode, large text, high contrast, colour-blind friendly colours,
  dyslexia-friendly lettering and spoken messages, in English, French, German, Spanish, Italian, Portuguese and Polish.
- **CircuitScope tab** — search for the board on the bench, then open the board viewer, error codes, guides and forums
  in a window of their own. Signing in is on the website and is optional.
- **Customer PDF reports you design** — drag the sections into order, rename them, and set the header, colours,
  fonts and photos.
- Tell us how it does with your meter, scope, programmer or eMMC reader.
- One style for the whole overlay in 1.0.0: the ticket, bar, timer, tools and chat match, every piece of text has its own size and
  colour, your logo can have text beside it, and the timer has a reset.
- New in 1.0.0: your own chat commands and reminders for Twitch and YouTube, viewer polls, clips, chapters and an end of stream
  summary, photos from your phone, booking-in and return checks, thermal cameras and microscope
  pictures side by side. It adds its own dock to OBS. Link your CircuitScope account to see what other repairers measured on the
  same board, and to share repairs and readings. Customer details and serial numbers are never sent
- New in 0.7.0: quotes with a record of who approved them, QR code labels, saved repairs, a repair timer, before and after photos,
  hotkeys that also work from a Stream Deck, overlays that follow your OBS scenes, looks you can share as a file, export to a
  spreadsheet, restoring a backup, reporting a problem and messages about new versions
- New in 0.10.0: open pages and tools in several windows and save your own layouts, move the panels around, reports in any
  paper size including receipt rolls, tools beside the stream preview, a box on the overlay for each tool, a home page,
  and it connects to OBS by itself. The freezing in 0.7.0 is fixed.

### Repair software, safer sign-ins and Repair Bench on the site
- **[Repair software](https://circuitscope.co.uk/software)** — useful programs for repairs (board viewers, flash
  programmers, serial terminals, USB drivers, logic analysers, PC diagnostics, phone tools and more), with links to
  each maker's own site, prices and licences, plus everything CircuitScope itself is built with. Board pages show
  **useful software for that device**, and members can suggest more.
- **Safer sign-ins** — a phone or computer you haven't used for 40 days is signed out by itself, and every 90 days each
  device asks you to **confirm it's you**: your password, an emailed code, your authenticator app or a backup code,
  Google, or approving it on another device where you're signed in by picking the matching number. Account → Security
  shows your device, and has **Sign out every other device**.
- **[OBS Repair Bench on the site](https://circuitscope.co.uk/tools/streaming/repair-bench)** — what the app does,
  screenshots, a walkthrough video and the download, straight from the site (with its SHA-256 so you can check it)
  or from GitHub.
- **Starting soon, Be right back and Away screens** — one press on the Stream desk covers the whole stream, with a
  countdown, your logo and your own picture. Overlays can have **background pictures** of your own, too.
- The notifications page now opens on Unread, and **All** is shown in pages of 10, 25, 50 or 100.

### One search box, a report for your customer and board revisions side by side
- **Search everything from one box** — boards, part numbers, error codes, guides and tools together, as you type
  (press **/** or **Ctrl K** anywhere). It now works for visitors too, and on wide screens it's a search box right in
  the header. With nothing typed it shows what you looked at recently.
- **Carry on where you left off** — your latest repairs and the boards, parts and guides you viewed last, at the top
  of your home page.
- **[Customer repair report](https://circuitscope.co.uk/tools/log)** — turn a board-viewer session or photo repair log
  into a tidy report for your customer: your business name and logo, the fault, the work done, parts replaced,
  measurements, before-and-after photos, charges and warranty. Change any text, then print it or save it as a PDF.
  Your business details stay in your browser — nothing you type on it is sent to the site.
- **[Compare boards](https://circuitscope.co.uk/boards/compare)** — two or three revisions of a board side by side:
  the parts that changed (another part number, value or size), the parts only some revisions have, and the test
  points. There's a **Compare** button on every board page.
- **A clearer home page** — "What's wrong with your device?" comes first (on phones it's on the first screen), the
  feature boxes are one line each, and small grey text throughout the site is bigger and easier to read.

### Thousands of parts filled in
- Our research team went through every part on the site. Real part numbers get a description, the maker, the
  package, the **maker's datasheet link** and, for chips, the **pin table** — checked against the maker's own
  datasheet. Console chips without public datasheets are described from the console research community's
  documentation, and marked with how sure we are.
- Resistors, capacitors and inductors with a known value get their value, tolerance, voltage rating and size, plus
  what they should read off the board (and that a capacitor shouldn't be shorted).
- Parts whose part number doesn't match the kind of part were listed for the moderators to check rather than
  changed.

### Streaming: run it all from the website
- The overlays and scenes in OBS stay exactly as they are; everything is **controlled from the website** — the look
  under Account → Streaming, and your instruments, timer and "now working on" line on the
  [Stream desk](https://circuitscope.co.uk/tools/streaming/desk). The separate OBS dock has been retired (an old dock
  in OBS now says how to remove it).

### Steadier when the hosting is slow
- Pages, pictures, fonts and styles are kept in memory, so the site keeps answering when the server's storage is
  slow, and a picture that can't be read in time no longer holds up the page.

### Removed
- Likes and following boards were taken off the site.

### Stream desk and overlays made your own
- **[Stream desk](https://circuitscope.co.uk/tools/streaming/desk)** — connect your multimeter, power supply and
  oscilloscope on one page and run them while you stream: switch the meter's function, set the supply and turn its
  output on or off, run or stop the scope, log readings (L), run the repair timer (T) and set the "now working on"
  line. Your overlays follow everything, and **Pause** takes a tool off the stream straight away.
- **Overlays your way:** your own logo (in the title row, beside the values or in the corner), separate sizes for the
  titles, big numbers and other text, text left / centre / right, the title row at the top, bottom or hidden — for
  all overlays at once, or **each overlay on its own** (its own style, colours and even its own title).
- **Shrink to fit the OBS box:** an overlay bigger than its browser source gets smaller instead of being cut off.
- The overlays **no longer flash** as they update, the small "circuitscope" mark is gone, and Account → Streaming
  has a preview that stays in view (and works properly on phones).

### Tools that work like apps
- **Every tool now looks and works like software in the page:** a toolbar along the top (back to all tools, the
  tool's name and its main buttons), a status bar showing what's connected, and a **Focus** mode that hides the rest
  of the site so the tool fills the screen (Esc to leave).
- **Step-by-step guides, only when you want them:** press **Guide** (or ?) for numbered steps on using that tool.
  It's off by default and remembered for each tool, so the page stays clean once you know your way around.
- **Console error readers look like software:** one control strip (console, connect, read) with the results and
  the console's own output side by side underneath. The wiring diagrams and pad tables moved into the guide.
- **Sources and credits along the bottom** of every tool, so the tool itself gets the full width. The multimeter, power supply, oscilloscope and flash programmer list the
  open-source projects and published protocols they build on.
- **Boardview viewer:** before a file is open the board area takes the full width; the notes about your own files
  sit below it.

### Multimeter: switch functions and pick your sounds
- **Function buttons** — DC / AC volts, resistance, continuity, diode, capacitance, DC / AC amps, frequency and
  temperature. Where the meter allows it (UNI-T UT61E+, SCPI bench meters) the page switches the meter itself;
  otherwise it tells you which way to turn the dial and follows what the meter is set to.
- **Your own sounds** for the continuity beep, the alarm, a logged reading and good / not sure / wrong readings in
  the board viewer — 10 built in, or your own audio file (up to 30 MB and 10 seconds). Kept in your browser.
- Clearer wording on using a multimeter as an ammeter, and the USB tester in the power supply tool.

### Pages stay up when the database is busy
- Visitors and search engines get a saved copy of board and guide pages without waiting for the database — and
  when the database is struggling, an older copy straight away instead of "Back in a moment".

### Streaming overlays page
- **[circuitscope.co.uk/tools/streaming](https://circuitscope.co.uk/tools/streaming)** — what the overlays show,
  live examples, how to style them and how they get into OBS. Anyone can read it; the download needs a free account.
- The **Preview** button on your overlay links now shows the overlay on a chequered background.

### Notifications
- The notifications page shows **everything, newest first, and loads more as you scroll** — with All / Unread tabs,
  a filter by kind, mark one or all as read, and delete one or every read one.

### Your bench instruments in the browser
- **Multimeter** — Bluetooth, USB and serial meters on screen (OWON, ZOYI / Aneng, UNI-T UT61E+ with its buttons on
  screen, Fluke 287/289, SCPI bench meters) — or **any meter read through a camera** pointed at its display. Big
  reading, live graph, min / max / average, hold and relative, continuity beep, alarms, and logging by hand, once the
  reading is steady, or every few seconds.
- **Use a phone or second computer** as the meter camera or the meter's connection: scan a QR code and its readings
  appear on your main screen.
- **Power supply and current draw** — Riden, Korad and SCPI supplies (Rigol, Siglent, OWON, Keysight) and FNIRSI USB
  power meters: set the voltage and current limit, switch the output, and **capture the current a board draws as it
  starts up**, then compare it with a working board — including known-good curves members share.
- **Oscilloscope** — waveforms from Rigol, Siglent and Keysight scopes over USB (plus their own screenshots), a
  Hantek 6022 run directly from the page, or a sound card for audio signals. Trigger, cursors, X-Y, a spectrum view
  and measurements (Vpp, RMS, frequency, duty, rise time).
- **Flash chip programmer** — read a BIOS or firmware chip with a Raspberry Pi Pico (serprog) or a CH341A, read it
  twice and compare, check the dump, edit it in a hex editor, and write it back with erase, write and verify (only
  the blocks that changed). Console dumps are read-only here, and nothing is ever decrypted.
- All of them work on their own, inside the board viewer, and add their results to the repair you're working on.

### Photo repair log: live camera
- **Any camera** — webcam, USB microscope or phone — held over the board: tap where you measure, and a connected
  meter **fills each reading in by itself** once it's steady. Plan several spots first and they fill in order.
- **Follow the probe (beta):** put a coloured dot near the probe tip and readings are logged where you hold it.
- The photo repair log is now a repair job too: results from the meter, scope, power supply, flash programmer and
  other tools you open alongside it are added to the log.

### Streaming overlays
- **Show your repair on stream:** live overlays of your meter, power supply, scope, readings, repair steps, fault
  finder step, a timer and a "now working on" line, for OBS, Streamlabs or any app with a browser source.
- **Make them yours** — colours, fonts, size, cards / lower-third bar / text only — from your account or from a
  dock inside OBS, and an OBS script that adds them to your scene in one click. Needs a (free) account.

### Free for everyone — sign in only to save
- **No account needed** for the boardview viewer, part identifier, photo repair log and all the console error
  readers. Registering (free) is only needed to save your work; until then it stays in your browser.
- **Board and part pages are fully public**, including schematics, pinouts, expected readings and datasheets.

### New tools
- **Fault finders** — pick a fault and answer a few questions to reach the likely cause, the parts to check and the
  right tool. 11 so far: PS5 won't turn on and no picture, PS4 blue light, PS3 yellow light, Xbox Series and Xbox
  One won't turn on, Xbox 360 red ring, Switch won't turn on, Switch dock shows nothing on the TV, controller drift
  and laptop won't power on. Opened from a board, the parts it names link to that board's parts. "Was this right?"
  helps us improve them.
- **Meter reading checker** — pick a board and part, type your readings (diode mode, voltage, resistance, OL) and
  see which are normal, a little off, shorted or open, with advice. Members can add readings from a working board.
- **Model number lookup** — type the model number, or take a photo of the label, to see exactly which console it
  is (year, region, disc or digital…), where to find the label, and which boards match. Board search understands
  model numbers too.
- **NOR / NAND dump checker** — checks a PS3 NOR or NAND, PS4 NOR, Xbox 360 NAND or PC BIOS dump for blank areas,
  stuck bits, byte-swapping, a doubled chip size and missing sections, and compares two or three reads. It runs in
  your browser: nothing is uploaded and nothing is decrypted.
- **Boardview viewer for your own files** — open your own BRD, KiCad, Eagle, Altium, PADS, GenCAD, IPC-2581 or
  EasyEDA file (and more) in the board viewer. Nothing is kept on the site. Add your own notes and readings, run a
  repair session on it, and save it all as a package to open again later.
- **USB microscope viewer** — zoom, pan, freeze, sharpen, grid and crosshair, measure in millimetres against a known
  part size, and take snapshots.
- **Quick testers** — screen (dead pixels, backlight bleed, banding, ghosting), keyboard (rollover and key chatter),
  touch screen, and speakers and microphone.
- **Electronics calculators** — Ohm's law, voltage divider, LED resistor, resistor power, battery run time, PCB
  trace width, wire voltage drop and the nearest standard resistor value. Type values the way they're printed
  (4k7, 2.2M, 4R7).

### Board viewer
- **Follow the path** from a net through resistors, coils, fuses and diodes to the nets beyond.
- **Compare parts** to see the nets they share, and highlight ground and not-connected pins.
- **Tracks, vias and copper areas** from design files, on each layer. Tap a track to pick its net.
- **More file formats:** IPC-2581, EasyEDA Standard and Pro, and BoardViewer BVR.
- **Tools beside the board:** open a fault finder, the meter reading checker, the microscope, the part identifier
  or a calculator in a floating panel over the board, or pop it out into its own window. Their results go into
  one repair job and its report.

### Console error readers
- **Wiring diagrams** for every reader: which adapter pin goes to which pad.
- **Clearer steps:** wire it up, pick the console, then connect — and the page checks the console is answering.
- **Results most serious first**, with harmless codes marked, the latest error flagged, and codes we don't know yet
  shown as "not identified yet" with a way to tell us what you found.
- **Copy or download** the codes as a text report. On the PlayStation readers, "Clear error log" only unlocks once
  the codes are copied, downloaded or saved, so nothing gets lost.
- On a phone or a browser that can't use serial adapters, the page says so and lets you send yourself the link.

### Controller tester
- DualSense and DualShock 4: firmware and hardware versions, and a speaker and microphone test for the DualSense.

### Finding your way
- **Tools page** grouped into Find the fault, Identify, Test a device, Workbench, and Buy and sell, with a search box.
- **"Tools for this board"** on every board page, a back-to-the-board link in each tool, related tools at the
  bottom of each tool, and your recently used tools.
- Tools and fault finders in the site search, and **Ctrl+K** (⌘K on a Mac) to search from anywhere.

### Free open-hardware boards
- Eight open-source boards with full board views: the Nintendo 64 motherboard (main chips), SummerCart64, two Game
  Boy cartridge boards, three SNES controller boards and the SparkFun RedBoard — each with its licence and a credit
  to its makers.

### Site
- New home and About pages, and board parts lists split into pages.
- Faster, steadier pages after moving to .NET 10, with fixes for busy moments.

### New tool: part identifier
- **Not sure what a part is?** Add up to 3 photos and draw a box round it. CircuitScope reads its markings — even
  laser-etched chip codes, with the optional "deep read" — and works out what it can.
- **Decodes** SMD resistor codes (including 1% EIA-96 codes), capacitor and tantalum codes, electrolytic capacitor
  ratings, glass fuse ratings, common diode, Zener, transistor and regulator families, and Samsung, SK hynix and
  Micron RAM part numbers (type, size and speed).
- **Resistor colour bands:** drag a line along a resistor for a first guess at its bands, corrected for warm or
  cool lighting, then check them in the band picker.
- **Measure it:** put a ruler or coin in the photo and it matches the part's size to common packages (0805,
  SOT-23, SOIC-8, capacitor cans, axial resistors…).
- **Matches the parts on your board first**, then the whole database. Open it from a part in the board viewer or
  from a reading in the photo repair log.
- **Learns from the community:** members can add marking codes and confirm what a part was, which teaches the
  look-alike check over time. Everything is checked by a moderator.
- It all runs in your browser. Nothing is sent to an AI service.

### New: component guide
- **Every kind of part on a board, explained:** resistors, capacitors, inductors, diodes, transistors, MOSFETs,
  regulators, chips, memory, crystals, fuses, connectors, switches, transformers and sensors — what each does, the
  types it comes in (with a drawing of each), how to identify it, how to test it with a multimeter and how it fails.
- **One search over all of it**, including marking codes (104, 107C, T2AL250V…) and board topics, with filters by
  group. Find it at Components → Component guide.
- Every component page links to its guide, and each guide opens the part identifier with that type already picked.

### Photo repair log
- A simpler repair session from your own photos: snap the board or the area you're working on, tap where you
  measured and log the reading — voltage, diode mode, resistance, continuity and more — with an optional expected
  value that turns the marker green, amber or red.
- **Markers your way:** a pin, or a square or circle drawn round the part, in the colour you choose.
- Link it to a board and its parts, connect a multimeter, and **share it under the board** so others with the same
  fault can see where you measured (checked by a moderator first). Shared repairs show on the board's page and the
  pages of the parts you tagged.

### For visitors
- The members' tools that still need an account — including the repair flip finder — can be opened to look around
  before you join (free).

### Guides and site
- **PCB types and the parts of a board:** a new guide linked from the components page — single, double and
  multilayer boards, HDI, flex and rigid-flex, board materials, pad finishes, vias, and what's inside common devices.
- Faster pages: smaller icon downloads and adverts that load after the page.
- **Steadier under load:** the site uses its memory more carefully and handles bursts of visits without falling
  over — at worst you'll see "Back in a moment" for a few seconds instead of an error.

## November 2026

### Board viewer: repair sessions
- **Start a repair session** on any board, give it a name, and log your readings pin by pin. It saves to your repair
  log so you can carry on later, pause it, or finish it with a printable repair report.
- **Readings checked as you go:** each pin shows what it should read, and your reading is ringed green (in range),
  yellow (within 5%) or red (way off), with a plain explanation of what a wrong value usually means.
- **Connect a multimeter:** Bluetooth meters (OWON, ZOYI / Aneng and similar), UNI-T USB cables and serial meters.
  The live value shows next to the pin, ready to log, or logs itself once the reading is steady.
- **Fault rules:** members can suggest rules that link readings to an error code and a fix guide, and moderators
  approve them. When your readings match a rule, the viewer tells you.
- **Problems found, test plans and a short finder:** every out-of-range reading in one list, a step-by-step plan
  for the part you picked (every pin by default), and a list of suspect parts when a rail is shorted.
- **Repair steps** with photos, before-and-after readings, and the option to share your readings with the community.
- **Layouts:** tabs, step by step, or two columns; the panel side by side with the board or underneath it, resizable,
  and it can be **popped out** into its own window (handy on a second screen) while staying linked to the board.

### Repair flip finder
- **Job lots:** spots "10 x", "job lot of 3", "pair of" and more, shows the price per item, and works out the profit
  for the whole lot. Mixed lots (for example 2 consoles + 3 controllers) are priced part by part.
- **Listings with options:** when a listing lets you choose (colour, storage, fault…), each option is priced on its own.
- **Other languages:** listings on eBay Germany, France, Italy, Spain and the Netherlands are understood.
- **Bid advice:** "bid up to £X" for auctions, "within your limit" for Buy It Now, and a suggested offer when a
  seller takes offers.
- **Real parts prices** from eBay, with buy links, instead of rough ranges.
- **Your own numbers:** selling fees, postage, your time, the profit you want, and parts you already have.
- **My flips:** star listings, mark them bought and sold, see your real profit, profit by month and how each fault
  went — and share your flip record on your profile if you want to.
- **Saved searches with alerts**, a price watch on starred listings, "ending soon" auctions, and collection near
  your postcode (ZIP code in the US).
- **Warnings** for missing parts, locked or banned devices, photo-only listings, repair services, import models,
  relisted items and more.
- Fault reading now understands the PS3 yellow light and Xbox 360 red ring, ignores things like "HDMI cable included"
  or "with ABXY buttons", and links to guides for the right device.
- A cleaner layout that uses the space on wide screens, and each listing's photos in the picture viewer.

### Board viewer and parts
- The board viewer works like a real boardview tool: search parts and nets, flip sides, measure, pin numbers,
  net lines, a minimap, full screen and keyboard shortcuts.
- Community readings (diode, voltage, resistance) on each net, and notes pinned to the board.
- **Build a boardview from PDFs:** upload a board's assembly drawings and schematic, and CircuitScope works out the
  parts, pins and nets.
- Imports from more design files (KiCad, Eagle and others), with pads, nets and the board outline.
- **Part numbers by value:** real, buyable part numbers for unnamed resistors and capacitors.
- Schematic details now update the parts already on a board instead of adding duplicates.

### Tools
- **Controller tester** for gamepads, wheels, flight sticks, guitars, drums and more, with stick drift, calibration
  and adaptive trigger tests.
- **Console error readers** for PS5, PS4, PS3, Xbox One / Series and Xbox 360, plus a serial monitor.
- **Repair log** to keep your results.

### Site
- Faster pages, better search and a new guide search that matches every word.
- Repair flips on member profiles.
- Typing indicators and unread-message reminders in chat.

## October 2026
- CircuitScope went live.
- Board database, component pages with datasheets, error codes & troubleshooting, and repair guides.
- AR viewer: point your camera at a board to see its parts.
- Forums, chat, friends, and the donor parts exchange.
- Two-step sign-in and email alerts.
- Members can submit boards, guides, fixes and error codes, with moderation.
