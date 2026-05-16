# 📍 Coordinate Finder

A lightweight, browser-based tool for picking and exporting pixel coordinates from images. No install, no server — just open the HTML file and go.

Built by **Swartzz** for mapping out coordinate arrays for use in Java and similar projects.

---

## ✨ Features

- **Click to place points** on any loaded image
- **Multi-group system** — organize coordinates into named groups, each with its own scale and offset
- **Zoom & pan** — mouse wheel to zoom, right-drag to pan
- **Snap-to-grid** — configurable grid size with optional visual grid overlay
- **Right-click to delete** the nearest point in the active group
- **Undo / Redo** — full history per group (also Ctrl+Z / Ctrl+Y)
- **Live cursor coordinates** shown in real time as you hover the canvas
- **Image layers** — load multiple images with per-layer scale, opacity, and position controls
- **Output panel** — auto-generates Java-style `int x[]` and `int y[]` arrays for the active group
- **Copy button** — one-click copy of the output
- **Export / Import** — save and restore your coordinate session as JSON
- **localStorage persistence** — your session survives page refreshes automatically

---

## 🚀 Getting Started

1. Download or clone this repo
2. Open `CFv8.html` in any modern browser (Chrome, Firefox, Edge)
3. Load an image using the **Images** file picker
4. Click anywhere on the canvas to place coordinate points
5. Copy the generated array output from the bottom panel

No dependencies. No build step. No internet required.

---

## 🖱️ Controls

| Action | How |
|---|---|
| Place point | Left-click on canvas |
| Delete nearest point | Right-click near a point |
| Zoom | Mouse wheel |
| Pan | Right-click drag |
| Undo | Ctrl+Z or the Undo button |
| Redo | Ctrl+Y or the Redo button |

---

## 🗂️ Groups

Groups let you track multiple independent sets of coordinates in the same session.

- Click **+ Add Group** to create a new group
- Click a group card to make it active — points are always placed into the active group
- Each group has its own **Offset X/Y** and **Scale** to shift or scale its output values
- Use **Clear Active** to wipe just the active group, or **Clear All** to reset everything

---

## 💾 Session Export / Import

Click **⬇ Export** to save your coordinate groups as a `.json` file.  
Click **⬆ Import** to load a previously exported session.

> Note: Image data is not included in exports (images are large). You'll need to re-load your images after importing a session.

---

## 📤 Output Format

The output panel generates coordinate arrays for the active group:

```java
// Group: MyGroup
int x[] = {120, 240, 360};
int y[] = {80, 160, 240};

xy = [x, y]
1[120, 80]    2[240, 160]
3[360, 240]
```

---

## 🛠️ Snap & Grid

Enable **Snap** to lock placed points to a grid. Set the grid size in the input next to the toggle (default: 10px).  
Enable **Grid** to draw the grid visually on the canvas — helpful for precise alignment.

---

## 📁 File Structure

```
coordinate-finder/
└── CFv8.html      # The entire tool — single self-contained file
└── README.md
```

---

## 🌐 Browser Compatibility

Works in any modern browser with HTML5 Canvas support.

| Browser | Supported |
|---|---|
| Chrome | ✅ |
| Firefox | ✅ |
| Edge | ✅ |
| Safari | ✅ |

---

