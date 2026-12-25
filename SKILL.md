---
name: escpos-skill
description: >
  ESC/POS thermal and POS receipt printers: build, debug or explain the bytes a printer receives,
  or configure a library that sends them. Use for receipts, barcodes, QR codes, photos and logos,
  paper cuts, cash drawers, code pages and printer status. Holds paper-tested results for the
  POS-80 / VOZY G80 (USB 0416:5011).
---

# ESC/POS

Printers that claim ESC/POS differ from each other and from their own manuals. Rank the evidence: **paper** (a result seen printed on that model) beats that model's manual, which beats the general files in `references/`.

## 1. Name the printer

Ask, or read the self-test page (on most printers: hold FEED while switching on).

- **POS-80, VOZY G80 or 80-V-LL** (USB `0416:5011`, firmware `80.E-Z09-AA`): use section 2. Other printers share that USB ID, so confirm with the self-test page when a result has to be certain.
- **Any other printer**: its own manual decides, and section 2 does not apply to it.
- **Unknown**: build standard bytes and tell the user which parts depend on the model: cut type, distance units, code pages, PDF417 and page mode.

## 2. POS-80 (VOZY G80), proven on paper

576 dots per line, 48 columns in Font A, 203 dpi (8 dots per mm).

| To do this | Send | What the paper showed |
|---|---|---|
| Cut | `1D 56 42 03`, or `1D 56 01` after feeding | Always a partial cut: `ESC i`, `ESC m` and `GS V` with 0, 1, 65 and 66 all leave one point joined. A full cut is not available |
| Set the space between text lines | `ESC J n` in place of the LF; it prints the line and feeds n × 0.125 mm (`1B 4A 28` = 5 mm) | `ESC 3 n` has no effect on text. LF always feeds 3.75 mm (30 units) |
| QR code | `GS ( k`, or `1B 5A 00 n k dL dH data` (`ESC Z`: k = dots per module) | Both scan. `ESC Z` takes n as a number: 0 = L, 1 = M, 2 = Q, 3 = H. The letters do not scan |
| Any other 2D code | A QR code | PDF417 prints and scans, but reads back as question marks |
| Photo | One `GS v 0` for the whole image, 72 bytes wide, already dithered to 1 bit; then `1B 4A 1E`, `1D 56 42 03` | Clean over USB. Over Bluetooth a 72-byte-wide image shows a line every 96 rows, however fast it is sent, and `GS 8 L` + `GS ( L` (accepted) shows the same lines. Cause: Bluetooth delivers about 18 KB/s, printing needs 75 KB/s or more, and `GS s n` does not slow the printer. Double width (`GS v 0` with m = 1, 36 bytes per row) works but keeps the lines. Several `GS v 0` bands add more lines |
| Tones in a photo | Keep ink below about 60% in areas that need detail | A clustered-dot halftone stops getting darker at about 70% ink, Floyd-Steinberg at about 50%. Solid black prints blotchy and lighter than 60% |
| Place things side by side | Tabs, `ESC $` and `ESC a`, or draw the block as one image | `ESC W` prints garbage, and images ignore page mode |
| Accents and `€` | `ESC t` 0 = PC437, 2 = PC850, 16 = WPC1252, 19 = PC858 (`€` = `D5`) | Correct. Chinese mode is off at power-on. No page here has `₱`: print `PHP` or an image |
| Check it is ready | `DLE EOT` 1 to 4 | Answers over USB. Ready, with paper: `16`, `12`, `12`, `12` |

Not tested yet: cash drawer, stored logos (`FS q` / `FS p`), buzzer.

Vendor commands starting `1F 1B` or `1B 4E` write permanent settings, and `1F 1B 16 0B` can start a firmware upgrade. Change those settings with the vendor's Setup Tool. The one vendor command to send is `1F 11 04`, which prints the self-test page.

## 3. Build the bytes

Open the one file that covers the command when you need exact ranges, bit maps or mode rules:

| File | Commands |
|---|---|
| `references/01-control-flow.md` | HT, LF, CR, FF, CAN, ESC @, ESC FF, ESC L, ESC S, ESC i, ESC m, GS V, GS :, GS ^ |
| `references/02-text-formatting.md` | ESC !, ESC E, ESC G, ESC M, ESC -, ESC SP, ESC t, ESC R, ESC V, ESC {, GS !, GS B, ESC %, ESC &, ESC ? |
| `references/03-positioning-layout.md` | ESC 2, ESC 3, ESC D, ESC $, ESC \, ESC a, ESC J, ESC d, ESC T, ESC W, GS $, GS \, GS L, GS W, GS P |
| `references/04-hardware-status.md` | DLE EOT, DLE ENQ, DLE DC4, ESC =, ESC p, ESC c 3, ESC c 4, ESC c 5, GS I, GS a, GS b, GS r |
| `references/05-images-graphics.md` | ESC *, GS *, GS /, GS v 0, FS p, FS q |
| `references/06-barcodes-2d.md` | GS k, GS H, GS f, GS h, GS w, GS ( k for QR and PDF417 |

Those files copy **one manual for one 180 dpi printer**. The bytes are standard. The cut types, distance units (1/180 and 1/360 inch), 4.23 mm line spacing, image densities and code-page numbers belong to that printer, so take them from the target printer.

Two rules that are easy to miss:

- `GS k` and `GS v 0` need an empty line buffer. End the text line with LF first.
- `FS q` writes flash memory and resets the printer. Send it at most 10 times a day, then initialise again.

## 4. Check on paper

The printer accepting the bytes proves nothing about the print. Call a layout, code or cut working only after someone has scanned it or looked at the paper, and say so when nobody has.
