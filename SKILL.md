---
name: escpos-skill
description: >
  ESC/POS thermal and POS receipt printers: build, debug or explain the bytes a printer receives,
  or configure a library that sends them. Use for receipts, barcodes, QR codes, photos and logos,
  paper cuts, cash drawers, code pages and printer status. Holds paper-tested results for one
  POS-80 printer (80-V-LL / VOZY G80, USB 0416:5011).
---

# ESC/POS

Printers that claim ESC/POS differ from each other and from their own manuals. Rank the evidence: **paper** (a result seen printed on that model) beats that model's manual, which beats the general files in `references/`.

## 1. Name the printer

Ask for the model, or read the self-test page (on most printers: hold FEED while switching on).

- **The tested printer**: the self-test shows `80-V-LL`, firmware `80.E-Z09-AA`, or the Bluetooth name is `VOZY G80`. Section 2 applies as fact.
- **Some other or unconfirmed "POS-80"**, even with USB ID `0416:5011`: many printers share that name and ID, and some behave differently (another one documents a full cut). Use section 2 as a likely guess, say so, and ask for the self-test page.
- **Any other printer**: its own manual decides. Section 2 does not apply.
- **No model and no manual**: keep to `ESC @`, `ESC a`, `ESC E`, `GS !`, LF, `ESC d`, `GS k` and `GS v 0`, which all seven vendor manuals we compared document. Tell the user what depends on the model: paper width, cutter and cut type, distance units, barcode widths, code pages, QR, PDF417 and page mode.

## 2. The tested printer (80-V-LL / VOZY G80)

One unit, checked on paper. 576 dots per line, 48 columns in Font A, 203 dpi (8 dots per mm).

| To do this | Send | What the paper showed |
|---|---|---|
| Cut | `1D 56 42 03` (feeds to the cutter, then cuts) | Always a partial cut: `ESC i`, `ESC m` and `GS V` with 0, 1, 65 and 66 all leave one point joined. No command gave a full cut |
| Set the space between text lines | `ESC J n` in place of the LF; it prints the line and feeds n × 0.125 mm (`1B 4A 28` = 5 mm) | `ESC 3 n` has no effect on text. LF after normal-height text feeds 3.75 mm (30 units), and more after taller text |
| QR code | `GS ( k`, or `1B 5A 00 n k dL dH data` (`ESC Z`: k = dots per module) | `GS ( k` scans at 5 dots per module, `ESC Z` at 6. `ESC Z` takes n as a number: 0 = L, 1 = M, 2 = Q, 3 = H. The letter `M` does not scan |
| PDF417 | A QR code instead | PDF417 prints and scans, but reads back as question marks |
| Photo | One `GS v 0` for the whole image, 72 bytes wide, already dithered to 1 bit; then `1B 4A 1E`, `1D 56 42 03` | No clear lines over USB. Several `GS v 0` bands add lines over Bluetooth |
| Photo over Bluetooth | The same, over USB, when lines matter | A white line every 96 rows. Data arrives at about 18 KB/s (Bluetooth Low Energy from one laptop; phones not measured), and printing needs 75 KB/s or more. Sending faster, `GS 8 L` + `GS ( L`, double width (`GS v 0` with m = 1) and `GS s 0` do not remove the lines. Over USB, `GS s` 0, 1 and 3 did not slow printing |
| Tones in a photo | In areas that need detail, at most about 60% ink with a clustered-dot halftone, 45% with Floyd-Steinberg | They stop getting darker at about 70% and 50%. Solid black prints blotchy and lighter than 60% |
| Place things side by side | Tabs (`ESC D`) and `ESC a`, or draw the block as one image | `ESC W` prints garbage, and images ignore page mode |
| Accents and `€` | `ESC t` 0 = PC437, 2 = PC850, 16 = WPC1252, 19 = PC858 (`€` = `D5`) | Correct. Chinese mode is off at power-on. None of these four has `₱`: print `PHP` or an image |
| Check it is ready | `DLE EOT` 1 to 4 (`10 04 n`) | Answers over USB, in hex `16 12 12 12` when ready. Test the bits: online is bit 3 of reply 1 at 0, paper present is bits 5 and 6 of reply 4 at 0. Bit 2 of reply 1 follows the cash drawer |

Not tested: `ESC $`, cash drawer, stored logos (`FS q` / `FS p`), buzzer.

Most vendor commands starting `1F 1B` or `1B 4E` write permanent settings, and `1F 1B 16 0B` can start a firmware upgrade. Change settings with the vendor's Setup Tool. `1F 11 04` is safe to send: it prints the self-test page.

## 3. Build the bytes

Open the file that covers a command when you need its exact ranges, bit maps or mode rules:

| File | Commands |
|---|---|
| `references/01-control-flow.md` | HT, LF, CR, FF, CAN, ESC @, ESC FF, ESC L, ESC S, ESC i, ESC m, GS V, GS :, GS ^ |
| `references/02-text-formatting.md` | ESC !, ESC E, ESC G, ESC M, ESC -, ESC SP, ESC t, ESC R, ESC V, ESC {, GS !, GS B, ESC %, ESC &, ESC ? |
| `references/03-positioning-layout.md` | ESC 2, ESC 3, ESC D, ESC $, ESC \, ESC a, ESC J, ESC d, ESC T, ESC W, GS $, GS \, GS L, GS W, GS P |
| `references/04-hardware-status.md` | DLE EOT, DLE ENQ, DLE DC4, ESC =, ESC p, ESC c 3, ESC c 4, ESC c 5, GS I, GS a, GS b, GS r |
| `references/05-images-graphics.md` | ESC *, GS *, GS /, GS v 0, FS p, FS q |
| `references/06-barcodes-2d.md` | GS k, GS H, GS f, GS h, GS w, GS ( k for QR and PDF417 |
| `references/07-libraries.md` | Settings to change in python-escpos, escpos-php, node-thermal-printer and receipt-printer-encoder |

Files 01 to 06 copy **one manual for one 180 dpi printer**. The bytes are standard. The cut types, distance units (1/180 and 1/360 inch), 4.23 mm line spacing, barcode widths in mm, image densities and code-page numbers belong to that printer, so take them from the target printer.

Two rules that are easy to miss:

- `GS k` and `GS v 0` need an empty line buffer. End the text line with LF first.
- `FS q` writes flash memory and resets the printer. Send it at most 10 times a day, then initialise again.

## 4. Check on paper

The printer accepting the bytes proves nothing about the print. Call a layout, code or cut working only after someone has scanned it or looked at the paper, and say so when nobody has.
