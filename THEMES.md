# 🎨 SPARSH SETU — Color Theme System & Documentation

SPARSH SETU features a dynamic multi-theme engine supporting 4 curated color themes plus Dark Mode.

---

## 🌸 Available Color Themes

| Theme ID | Name | Accent Colors | Best Suited For |
| :--- | :--- | :--- | :--- |
| `rose` *(Default)* | **Dusty Rose** | Soft Dusty Rose, Blush Pink, Muted Mauve | Feminine & Caring Rural Health NGO branding |
| `lavender` | **Lavender Blossom** | Gentle Lavender, Soft Violet, Iris Mauve | Calm, Trustworthy Medical Care |
| `sage` | **Sage Nature** | Sage Green, Mint Leaf, Botanical Forest | Community Health & Nutrition Programs |
| `amber` | **Warm Amber** | Terracotta Peach, Warm Amber, Sand Gold | Energetic Social Impact & Emergency Drives |

---

## 🌙 Dark Mode (`.dark`)

In addition to theme presets, Dark Mode changes the canvas background to **Deep Charcoal (`#19141A`)** and **Velvet Dark Plum (`#221B23`)** while maintaining theme highlights for high legibility and night viewing.

---

## 💻 How Theme Switching Works

The theme switcher is embedded directly into the top navigation bar. Users can click any color dot or use JavaScript:

```javascript
// Change theme dynamically
window.switchColorTheme('lavender'); // 'rose', 'lavender', 'sage', 'amber'

// Toggle Dark Mode
window.toggleDarkMode();
```

Selected themes are saved to `localStorage` under `sparsh_setu_state_v1` and restored automatically when visitors return.
