# Reference: Control & Flow Commands

Commands that control the print buffer lifecycle, mode switches, and cutting.

---

### HT

```json
{
  "command_name": "HT",
  "function_title": "Horizontal tab",
  "byte_sequence": {
    "ascii": "HT",
    "hex": ["09"],
    "decimal": [9]
  },
  "parameters": [],
  "context_rules": "Universal. Effective only after tab positions have been defined with ESC D. If the next tab stop exceeds the printing area, the printer moves to [printing area width + 1]; if HT is received at [printing area width + 1], the printer flushes the current line and starts tab processing from the next line. The default paper-roll tab grid is every 8 characters in Font A.",
  "agent_instructions": "Use this to move to the next configured horizontal tab stop instead of padding with spaces. Configure the tab map first with ESC D when you need deterministic columns."
}
```

### LF

```json
{
  "command_name": "LF",
  "function_title": "Print and line feed",
  "byte_sequence": {
    "ascii": "LF",
    "hex": ["0A"],
    "decimal": [10]
  },
  "parameters": [],
  "context_rules": "Universal. Prints the current print buffer and feeds one line using the current line spacing, then resets the print position to the beginning of the next line.",
  "agent_instructions": "Use this as the normal newline primitive when you want buffered text to print immediately and advance by the current line-spacing setting."
}
```

### CR

```json
{
  "command_name": "CR",
  "function_title": "Print and carriage return",
  "byte_sequence": {
    "ascii": "CR",
    "hex": ["0D"],
    "decimal": [13]
  },
  "parameters": [],
  "context_rules": "Universal, but behavior depends on the printer's automatic line-feed setting. When automatic line feed is enabled, CR behaves like LF; when automatic line feed is disabled, CR is ignored. The command resets the print start position to the beginning of the line.",
  "agent_instructions": "Do not rely on CR alone unless you control the printer's automatic line-feed setting. Use LF when you need consistent cross-device behavior."
}
```

### FF

```json
{
  "command_name": "FF",
  "function_title": "Print and return to standard mode in page mode",
  "byte_sequence": {
    "ascii": "FF",
    "hex": ["0C"],
    "decimal": [12]
  },
  "parameters": [],
  "context_rules": "Page-mode only. Prints the buffered page-mode data, deletes the buffer after printing, resets the page-mode print area to default, does not cut paper, and returns to the beginning of the line in standard mode.",
  "agent_instructions": "Use this to finish a page-mode composition and exit back to standard mode in a single command. Do not expect it to trigger cutting."
}
```

### CAN

```json
{
  "command_name": "CAN",
  "function_title": "Cancel print data in page mode",
  "byte_sequence": {
    "ascii": "CAN",
    "hex": ["18"],
    "decimal": [24]
  },
  "parameters": [],
  "context_rules": "Page-mode only. Deletes all print data in the current printable area; if earlier buffered data also exists inside the currently specified printable area, that data is deleted as well.",
  "agent_instructions": "Use this to abandon the current page-mode layout without printing it. Send it before re-buffering a new page composition."
}
```


### ESC FF

```json
{
  "command_name": "ESC FF",
  "function_title": "Print data in page mode",
  "byte_sequence": {
    "ascii": "ESC FF",
    "hex": ["1B", "0C"],
    "decimal": [27, 12]
  },
  "parameters": [],
  "context_rules": "Page-mode only. Prints all buffered data in the current printable area collectively, but unlike FF it does not clear the buffered data, does not clear ESC T or ESC W settings, and does not reset the current page-mode buffer position.",
  "agent_instructions": "Use this when you want to render the current page-mode buffer without leaving page mode or losing the buffered layout state."
}
```


### ESC @

```json
{
  "command_name": "ESC @",
  "function_title": "Initialize printer",
  "byte_sequence": {
    "ascii": "ESC @",
    "hex": ["1B", "40"],
    "decimal": [27, 64]
  },
  "parameters": [],
  "context_rules": "Universal reset-to-power-on-mode command. It clears the print buffer and restores the mode active at power-on, but it does not clear the receive buffer, macro definitions, NV bit images, or NV user memory, and it does not re-read DIP switch settings.",
  "agent_instructions": "Use this to recover to a known runtime state before starting a new print job, but do not assume it erases NV assets or unread input data."
}
```


### ESC L

```json
{
  "command_name": "ESC L",
  "function_title": "Select page mode",
  "byte_sequence": {
    "ascii": "ESC L",
    "hex": ["1B", "4C"],
    "decimal": [27, 76]
  },
  "parameters": [],
  "context_rules": "State-dependent. Effective only at the beginning of a line in standard mode. It switches the printer into page mode, moves the page-mode buffer position to the ESC T start position inside the ESC W print area, and activates page-mode copies of settings such as ESC SP and ESC 2/3. In page mode, ESC V, ESC a, ESC {, GS L, and GS W only update internal flags and do not execute normally. FS p, FS q, and GS v 0 are not available in page mode.",
  "agent_instructions": "Use this before building rotated or absolutely positioned page layouts. Enter page mode only when you also plan the matching ESC T, ESC W, and print/exit sequence."
}
```


### ESC S

```json
{
  "command_name": "ESC S",
  "function_title": "Select standard mode",
  "byte_sequence": {
    "ascii": "ESC S",
    "hex": ["1B", "53"],
    "decimal": [27, 83]
  },
  "parameters": [],
  "context_rules": "Page-mode only. Clears page-mode buffered data and the developed printable area, then returns the printer to standard mode. ESC W and ESC T are standard-mode setup commands only; GS $ and GS \\ are ignored in standard mode. Standard mode is also selected by power-on, reset, or ESC @.",
  "agent_instructions": "Use this to abandon page mode explicitly when you do not want to print the current page-mode buffer with FF."
}
```


### GS :

```json
{
  "command_name": "GS :",
  "function_title": "Start or end macro definition",
  "byte_sequence": {
    "ascii": "GS :",
    "hex": ["1D", "3A"],
    "decimal": [29, 58]
  },
  "parameters": [],
  "context_rules": "Macro-state command. The index marks this command as not available, but the PDF contains a full description, so support should be verified on target hardware. The first GS : starts macro definition, the next GS : ends it. Receiving GS ^ during macro definition aborts the definition and clears it. Macro storage is limited to 2048 bytes and is not cleared by ESC @.",
  "agent_instructions": "Use this only if the target printer actually supports macros. Wrap the exact command stream to record between a starting GS : and an ending GS :."
}
```


### GS V

```json
{
  "command_name": "GS V",
  "function_title": "Select cut mode and cut paper",
  "byte_sequence": {
    "ascii": "1) GS V m; 2) GS V m n",
    "hex": ["1D 56 m", "1D 56 m n"],
    "decimal": ["29 86 m", "29 86 m n"]
  },
  "parameters": [
    {
      "variable": "m",
      "range": "Form 1: m = 1 or 49; Form 2: m = 66",
      "logic_mapping": {
        "1_or_49": "Partial cut with one point center uncut",
        "66": "Feed to cutting position plus [n x vertical motion unit], then partial cut with one point center uncut"
      }
    },
    {
      "variable": "n",
      "range": "0 <= n <= 255 when m = 66",
      "logic_mapping": "Extra feed distance before cutting. If n = 0, feed only to the cutting position."
    }
  ],
  "context_rules": "Hardware-specific: requires an auto cutter. Effective only at the beginning of a line. The PDF notes that only partial cut is available; there is no full cut via GS V on this device. Feed distance uses the vertical motion unit from GS P.",
  "agent_instructions": "Use this when you need buffered cut control with optional pre-cut feed. Do not assume full-cut support from GS V on this printer family."
}
```


### GS ^ r t m

```json
{
  "command_name": "GS ^",
  "function_title": "Execute macro",
  "byte_sequence": {
    "ascii": "GS ^ r t m",
    "hex": ["1D", "5E", "r", "t", "m"],
    "decimal": [29, 94, "r", "t", "m"]
  },
  "parameters": [
    {
      "variable": "r",
      "range": "0 <= r <= 255",
      "logic_mapping": "Number of times to execute the macro. If r = 0, nothing is executed."
    },
    {
      "variable": "t",
      "range": "0 <= t <= 255",
      "logic_mapping": "Wait time between executions = t x 100 ms."
    },
    {
      "variable": "m",
      "range": "m = 0 or 1",
      "logic_mapping": {
        "LSB_0": "Execute the macro r times continuously at the interval specified by t",
        "LSB_1": "After waiting t, blink PAPER OUT LED and wait for FEED button; after the button press, execute once, repeating this process r times"
      }
    }
  ],
  "context_rules": "Macro-state command. The index marks this command as not available, but the PDF includes a full description, so confirm support on real hardware. If received during macro definition, the definition is aborted and cleared. When m=1, paper cannot be fed with the FEED button during macro execution.",
  "agent_instructions": "Use this only when macros are supported and already defined. Choose m=0 for unattended repetition or m=1 for operator-confirmed repetition."
}
```


### ESC i

```json
{
  "command_name": "ESC i",
  "function_title": "Execute paper full cut",
  "byte_sequence": {
    "ascii": "ESC i",
    "hex": ["1B", "69"],
    "decimal": [27, 105]
  },
  "parameters": [],
  "context_rules": "Hardware-specific: works only when the auto cutter is installed. The PDF provides no additional mode or feed parameters for this command.",
  "agent_instructions": "Use this only when the target printer has an auto cutter and you need an immediate full-cut command rather than the GS V partial-cut workflow."
}
```


### ESC m

```json
{
  "command_name": "ESC m",
  "function_title": "Execute paper partial cut",
  "byte_sequence": {
    "ascii": "ESC m",
    "hex": ["1B", "6D"],
    "decimal": [27, 109]
  },
  "parameters": [],
  "context_rules": "Hardware-specific: works only when the auto cutter is installed. The PDF provides no additional mode or feed parameters for this command.",
  "agent_instructions": "Use this only when the target printer has an auto cutter and you need the simple immediate partial-cut command."
}
```

## 3. 2D Symbol Commands

