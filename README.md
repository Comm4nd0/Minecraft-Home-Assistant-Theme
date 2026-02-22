# Minecraft Theme for Home Assistant

A Minecraft-inspired theme for [Home Assistant](https://www.home-assistant.io/) that brings the iconic block-game aesthetic to your smart home dashboard.

Supports both **light** and **dark** modes.

## Screenshots

<!-- Add screenshots of the theme in action here -->
<!-- ![Light Mode](screenshots/light.png) -->
<!-- ![Dark Mode](screenshots/dark.png) -->

*Screenshots coming soon*

## Color Palette

| Element | Light Mode | Dark Mode |
|---------|-----------|-----------|
| Primary (Grass Green) | `#5B8731` | `#7EC850` |
| Accent (Gold/XP) | `#D4A017` | `#D4A017` |
| Background | `#D7CDB5` Sand | `#1D1D1D` Obsidian |
| Cards | `#EDE4D0` Parchment | `#363636` Stone Brick |
| Sidebar | `#6B5B4E` Oak Wood | `#1A1410` Dark Oak |
| Error (Red Wool) | `#B02E26` | `#B02E26` |
| Warning (Orange Wool) | `#F9801D` | `#F9801D` |
| Success (Lime) | `#5E7C16` | `#5E7C16` |
| Info (Blue Wool) | `#3C44AA` | `#3C44AA` |

## Installation

### HACS (Recommended)

1. Make sure [HACS](https://hacs.xyz/) is installed in your Home Assistant instance
2. Go to **HACS** > **Frontend**
3. Click the **three dots** menu in the top right > **Custom repositories**
4. Add this repository URL with category **Theme**
5. Click **Install**
6. Restart Home Assistant

### Manual

1. Copy the `themes/minecraft.yaml` file into your Home Assistant `themes/` directory
2. Add the following to your `configuration.yaml` if not already present:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
3. Restart Home Assistant

## Activation

1. Go to your **User Profile** (click your avatar in the sidebar)
2. Under **Theme**, select **Minecraft**
3. Choose light or dark mode under **Theme Mode**

## License

MIT License - see [LICENSE](LICENSE) for details.
