# ESC/POS Printer Skill

An agent skill for generating, debugging, and reasoning about ESC/POS thermal printer command streams. It ranks its evidence: results seen on paper first, then the target printer's own manual, then a general command reference.

## What It Does

Gives your AI agent deep knowledge of the ESC/POS protocol, including:

- **79 commands** with exact hex byte sequences, parameter ranges, and bit maps
- Paper-tested results for the POS-80 / VOZY G80: cuts, line spacing, QR, PDF417, photos, code pages and status
- What depends on the printer model, and what is standard
- 1D barcodes (UPC-A/E, EAN, CODE39/93/128, ITF, CODABAR) and 2D symbols (QR Code, PDF417)
- Real-time hardware status queries, ASB, and error recovery
- pL/pH calculation rules for GS ( k payloads

## Install

| Agent | Command |
|---|---|
| Claude Code | `npx skills add Lordgrimz/escpos-skill -a claude-code` |
| Cursor | `npx skills add Lordgrimz/escpos-skill -a cursor` |
| Windsurf | `npx skills add Lordgrimz/escpos-skill -a windsurf` |
| Copilot | `npx skills add Lordgrimz/escpos-skill -a github-copilot` |
| Cline | `npx skills add Lordgrimz/escpos-skill -a cline` |
| Codex | `npx skills add Lordgrimz/escpos-skill -a codex` |
| Gemini CLI | `npx skills add Lordgrimz/escpos-skill -a gemini-cli` |
| Any agent | `npx skills add Lordgrimz/escpos-skill` |


## Repo Structure

```
escpos-skill/
├── SKILL.md                            # Main skill (printer check, POS-80 results, reference map)
├── references/
│   ├── 01-control-flow.md              # HT, LF, FF, ESC @, ESC L, GS V, ESC i/m, ...
│   ├── 02-text-formatting.md           # ESC !, ESC E, GS !, GS B, ESC t, ...
│   ├── 03-positioning-layout.md        # ESC $, ESC a, ESC W, GS L, GS P, ...
│   ├── 04-hardware-status.md           # DLE EOT, DLE ENQ, ESC p, GS a, GS r, ...
│   ├── 05-images-graphics.md           # ESC *, GS v 0, FS p, FS q, ...
│   └── 06-barcodes-2d.md              # GS k, GS ( k QR/PDF417, GS H/f/h/w, ...
├── benchmark.json                      # 6 test prompts for accuracy validation
├── LICENSE
└── README.md
```

## How It Works

1. **SKILL.md** is loaded when the agent detects ESC/POS-related queries (thermal printers, receipt printing, barcode commands, etc.)
2. The agent starts with the **Workflow Patterns** for job structure, then looks up specific commands in the **Quick Command Index**
3. For full parameter details, the agent reads the relevant **reference file** which contains complete JSON command objects with byte sequences, parameter ranges, bit maps, and usage instructions

## Accuracy

The files in `references/` copy one manual (`Commande ESCPOS.pdf`) for one 180 dpi printer. Command bytes are standard; cut types, distance units, image densities and code-page numbers differ between printers.

The POS-80 section in `SKILL.md` was tested on one printer (model 80-V-LL, firmware 80.E-Z09-AA) on 26 December 2026: codes were decoded from photos of the paper, and line spacing was measured against a printed ruler. Exception: the note on `ESC W` comes from earlier tests on the same printer. Bluetooth prints were sent from a laptop, not a phone. The cash drawer, stored logos and buzzer are untested.

## License

MIT
