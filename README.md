<div align="center">

<img src="assets/logo.png" width="140" alt="JM Dark Theme Logo" />

# JM Dark Theme

A collection of dark, light, and color-accent VS Code themes made by JoaoMateusREG.

</div>

---

## Theme Variations

### Dark Themes

| **JM Dark Base** (Original) | **JM Dark OLED** |
| :---: | :---: |
| Neutral dark with cyan accents | Pure black (`#000000`) high-contrast OLED |
| ![JM Dark Base](assets/previews/jm-dark-base.png) | ![JM Dark OLED](assets/previews/jm-dark-oled.png) |

| **JM Dark Ocean** | **JM Dark Emerald** |
| :---: | :---: |
| Deep navy with cobalt blue accents | Charcoal-slate with emerald green accents |
| ![JM Dark Ocean](assets/previews/jm-dark-ocean.png) | ![JM Dark Emerald](assets/previews/jm-dark-emerald.png) |

| **JM Dark Violet** | **JM Dark Rose** |
| :---: | :---: |
| Midnight plum with violet accents | Warm dark charcoal with rose accents |
| ![JM Dark Violet](assets/previews/jm-dark-violet.png) | ![JM Dark Rose](assets/previews/jm-dark-rose.png) |

| **JM Dark Amber** | |
| :---: | :---: |
| Espresso charcoal with warm amber accents | |
| ![JM Dark Amber](assets/previews/jm-dark-amber.png) | |

---

### Light Themes

| **JM Light Base** | **JM Light Warm** |
| :---: | :---: |
| Crisp white light theme with JM cyan accents | Soft warm paper (`#FAF7F2`) with teal accents |
| ![JM Light Base](assets/previews/jm-light-base.png) | ![JM Light Warm](assets/previews/jm-light-warm.png) |

| **JM Light Violet** | |
| :---: | :---: |
| Clean soft lavender-tinted light theme | |
| ![JM Light Violet](assets/previews/jm-light-violet.png) | |

---

## Installation

### VS Code

1. Install theme from the [Marketplace](https://marketplace.visualstudio.com/items?itemName=JoaoMateusREG.jm-dark-theme)
2. Go to **File > Preferences > Color Theme** (`Ctrl+K Ctrl+T`)
3. Select **JM Dark Theme** or any of its variations

### IntelliJ IDEA / JetBrains IDEs (2025.3+)

1. Generate the IntelliJ plugin package:
   ```bash
   npm run intellij:package
   ```
   This generates the theme resources in `intellij/resources/` and packages `dist/jm-theme-intellij-<version>.zip` (and `.jar`).
2. In IntelliJ IDEA, open **Settings > Plugins** (`Ctrl+Alt+S`), click the gear icon (⚙️), and select **Install Plugin from Disk...**
3. Select `dist/jm-theme-intellij-0.0.3.zip` (or `.jar`) and restart the IDE if prompted.
4. Go to **Settings > Appearance & Behavior > Appearance > Theme** and select any of the **JM Dark** or **JM Light** variations.

---

## Feedback

If you find any issues or have suggestions, feel free to open an issue on the [GitHub repository](https://github.com/JoaoMateusREG/JM-THEME).
