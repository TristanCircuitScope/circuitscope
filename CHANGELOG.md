# What's new on CircuitScope

Highlights of what's changed on [circuitscope.co.uk](https://circuitscope.co.uk), newest first.

## December 2026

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

### Photo repair log
- A simpler repair session from your own photos: snap the board or the area you're working on, tap where you
  measured and log the reading — voltage, diode mode, resistance, continuity and more — with an optional expected
  value that turns the marker green, amber or red.
- **Markers your way:** a pin, or a square or circle drawn round the part, in the colour you choose.
- Link it to a board and its parts, connect a multimeter, and **share it under the board** so others with the same
  fault can see where you measured (checked by a moderator first). Shared repairs show on the board's page and the
  pages of the parts you tagged.

### For visitors
- See more before you sign up: the board viewer shows the board's parts list, component pages show which pins and
  readings there are, and the members' tools can be opened to look around — joining (free) unlocks them.

### Guides and site
- **PCB types and the parts of a board:** a new guide linked from the components page — single, double and
  multilayer boards, HDI, flex and rigid-flex, board materials, pad finishes, vias, and what's inside common devices.
- Faster pages: smaller icon downloads and adverts that load after the page.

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
