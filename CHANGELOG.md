# What's new on CircuitScope

Highlights of what's changed on [circuitscope.co.uk](https://circuitscope.co.uk), newest first.

## December 2026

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
