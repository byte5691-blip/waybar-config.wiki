---

# 🎨 Add Your Own Icon

You can add your own custom app button/module to Waybar.

---

## 1 — Add module

Open config:

```bash
nano ~/.config/waybar/config.jsonc
```

Example module:

```json
"custom/discord": {
    "format": "",
    "on-click": "discord"
},
```

Flatpak version:

```json
"custom/discord": {
    "format": "",
    "on-click": "flatpak run com.discordapp.Discord"
},
```

---

## 2 — Add module to Waybar

Find:

```json
"modules-left": [
```

Add your module:

```json
"modules-left": [
    "custom/discord",
    "hyprland/workspaces"
],
```

You can place it anywhere you want.

---

## 3 — Add CSS style

Open style file:

```bash
nano ~/.config/waybar/style.css
```

Add:

```css
#custom-discord {
    background: rgba(18,18,24,0.92);
    color: white;

    border-radius: 16px;

    padding: 0 20px;

    margin-top: 6px;
    margin-bottom: 6px;
}
```

---

## 4 — Restart Waybar

```bash
pkill waybar && waybar
```

---

# 🔤 Find More Icons

Nerd Fonts icon website:

- [Nerd Fonts Cheat Sheet](https://www.nerdfonts.com/cheat-sheet?utm_source=chatgpt.com)

