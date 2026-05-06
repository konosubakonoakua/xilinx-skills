# Interactive GUI

Axion-HDL includes a web-based graphical user interface for managing your register maps visually. The GUI provides a complete workflow for viewing, editing, validating, and generating register interfaces.

## Installation

The GUI requires Flask. Install with GUI support:

```bash
pip install axion-hdl[gui]
```

Or install Flask separately:

```bash
pip install flask>=2.0
```

---

## Starting the GUI

### Basic Launch

```bash
axion-hdl --gui
```

This starts a local web server at `http://127.0.0.1:5000` and opens your default browser.

### With Source Files

```bash
axion-hdl -s ./rtl --gui
```

Pre-loads source files before starting the GUI.

### Custom Port

```bash
axion-hdl -s ./rtl --gui --port 8080
```

Use a different port (useful when 5000 is occupied).

---

