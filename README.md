# ESC/POS Printer Skill

An agent skill for generating, debugging, and reasoning about ESC/POS thermal printer command streams. All command data is sourced from the canonical ESC/POS command PDF with byte-level accuracy.

## What It Does

Gives your AI agent deep knowledge of the ESC/POS protocol, including:

- **79 commands** with exact hex byte sequences, parameter ranges, and bit maps
- Workflow patterns for receipts, barcodes, QR codes, page-mode labels, NV images, and cash drawers
- Standard vs page mode differences and pitfalls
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
├── SKILL.md                            # Main skill (YAML frontmatter + command index)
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

Every hex byte, parameter range, and bit map is cross-verified against the source PDF. The skill was evaluated with a 6-prompt benchmark covering QR byte sequences, cut commands, raster image naming, receipt composition, pL/pH calculation, and DLE EOT status parsing.

## License

MIT
