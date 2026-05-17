# MacDown Dark Themes

Custom dark rendering styles for [MacDown](https://macdown.uranusjr.com/) — because staring at a white preview panel all day is painful.

Two themes included:

| Theme | Vibe |
|-------|------|
| **One Monoki** | One Dark bg + Monokai syntax colors |
| **Tomorrow+** | Tomorrow Night palette, ported from MacDown's editor theme |

---

## Screenshots

### One Monoki
- Background: `#282c34` (One Dark)
- H1 red, H2 orange, H3 yellow, H4 green, H5 cyan, H6 purple
- Inline code pink, pre blocks on `#21252b`

<img width="1634" height="1081" alt="Screenshot 2026-05-17 at 6 24 57 AM" src="https://github.com/user-attachments/assets/a4d74209-6b76-4a85-86bb-77ee441b6313" />

### Tomorrow+
- Background: `#2d2d2d`
- All headings cyan `#66cccc`
- Strong orange, em yellow, blockquote salmon
<img width="1636" height="1070" alt="Screenshot 2026-05-17 at 6 24 40 AM" src="https://github.com/user-attachments/assets/8d06a380-353a-4a34-90db-bc888e2baca1" />

---

## Install

MacDown loads CSS files from its app bundle. Copy the theme files there:

```bash
cp "One Monoki.css" "/Applications/MacDown.app/Contents/Resources/Styles/"
cp "Tomorrow+.css" "/Applications/MacDown.app/Contents/Resources/Styles/"
```

Then restart MacDown and pick your theme:

**MacDown menu → Markdown → Rendering → (select theme)**

---

## One Monoki — Color Palette

| Element | Color | Hex |
|---------|-------|-----|
| Background | Dark grey-blue | `#282c34` |
| Body text | Soft grey | `#abb2bf` |
| H1 | Red | `#e06c75` |
| H2 | Orange | `#d19a66` |
| H3–H6 | Yellow | `#e5c07b` |
| Links | Blue | `#61afef` |
| Inline code | Pink-red | `#e06c75` |
| Code blocks | Dark | `#21252b` |
| Strong | Purple | `#c678dd` |
| Em | Green | `#98c379` |
| Blockquote | Green border | `#98c379` |

## Tomorrow+ — Color Palette

| Element | Color | Hex |
|---------|-------|-----|
| Background | Dark grey | `#2d2d2d` |
| Body text | Light grey | `#cccccc` |
| Headings | Cyan | `#66cccc` |
| Links | Green | `#99cc99` |
| Strong | Orange | `#f99157` |
| Em | Yellow | `#ffcc66` |
| Blockquote | Salmon | `#f2777a` |
| Lists | Blue | `#6699cc` |
| Code | Grey | `#999999` |

---

## Why

MacDown ships with Solarized Dark and a few light themes. The preview pane defaults to white — fine for 5 minutes, rough for hours. These themes match the dark editor feel end-to-end.

Built with [Claude Code](https://claude.ai/code) in under a minute.

---

## License

MIT
