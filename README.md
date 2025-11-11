# Godot Barcode Plugin

English | [中文](README_zh.md)

A real-time barcode generation plugin for the Godot Engine, supporting Code 39 and Code 128 barcode formats. Easily integrate barcode functionality into your Godot projects with this user-friendly addon.

![screenshot](screenshot.png)

## Features

- ✅ **Multiple Barcode Formats**: Supports Code 39 and Code 128 (A, B, C) standards
- 🎨 **Fully Customisable**: Adjust bar colours, background colours, and dimensions
- 📏 **Auto-scaling**: Barcode automatically fits the control size
- 🔤 **Human Readable**: Optional human-readable text display below barcode
- 🎯 **Real-time Preview**: See changes instantly in the Godot editor
- 🛠️ **Easy Integration**: Works seamlessly with Godot's UI system

## Supported Barcode Types

### Code 39

- Supports: 0-9, A-Z, and special characters (-, ., space, $, /, +, %)
- Use case: General purpose, inventory management
- Class: `BarCode39`

### Code 128 A

- Supports: ASCII 0-95 (uppercase letters, numbers, control characters)
- Use case: High-density encoding, shipping labels
- Class: `BarCode128A`

### Code 128 B

- Supports: ASCII 32-127 (uppercase, lowercase, numbers, symbols)
- Use case: General text encoding
- Class: `BarCode128B`

### Code 128 C

- Supports: Numeric pairs (00-99)
- Use case: Optimized for numeric data
- Class: `BarCode128C`

## Installation

### Method 1: Using the Asset Library (Recommended)

1. Open your Godot project
2. Go to **AssetLib** tab
3. Search for "barcode"
4. Click **Download** and then **Install**
5. Enable the plugin in **Project → Project Settings → Plugins**

### Method 2: Manual Installation

1. Download or clone this repository
2. Copy the `addons/barcode` folder into your project's `addons/` directory
3. In Godot, go to **Project → Project Settings → Plugins**
4. Find "barcode" in the list and set it to **Enable**

## Usage

### Basic Setup

1. In your scene, add a new node (e.g., `Control`, `VBoxContainer`)
2. Right-click the node and select **Add Child Node**
3. Search for one of the barcode types:
   - `BarCode39` for Code 39
   - `BarCode128A` for Code 128 A
   - `BarCode128B` for Code 128 B
   - `BarCode128C` for Code 128 C
4. Configure the barcode properties in the Inspector

### Inspector Properties

#### Basic Properties

- **Barcode Text**: The text to encode (must be valid for the selected barcode type)
- **Bar Colour**: Colour of the bars (default: black)
- **Space Colour**: Background/space colour (default: white)
- **Quiet Zone Percentage**: Width of the quiet zones on both sides (default: 10%)

#### Human Readable Text Properties

- **Enabled**: Show/hide text below the barcode
- **Font**: Custom font for the text
- **Font Size**: Size of the text (default: 16)

## API Reference

### Base Class: `Barcode` (extends Control, abstract)

#### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `barcode_text` | `String` | `""` | Text to encode into barcode |
| `bar_color` | `Color` | `Color.BLACK` | Colour of the bars |
| `space_color` | `Color` | `Color.WHITE` | Colour of spaces/background |
| `quiet_zone_percentage` | `int` | `10` | Quiet zone width (0-100%) |
| `human_readable_enabled` | `bool` | `true` | Show text below barcode |
| `human_readable_font` | `Font` | System Monospace | Font for readable text |
| `human_readable_font_size` | `int` | `16` | Font size for text |

#### Abstract Methods

```gdscript
func _validate_text(text: String) -> bool
```

Abstract method to validate the barcode text. Must be implemented in subclasses.

```gdscript
func _generate_bars() -> void
```

Abstract method to generate the bar patterns. The results should be saved to property `_codes`. Must be implemented in subclasses.

## Version History

### Version 0.1

- Initial release
- Support for Code 39
- Support for Code 128 (A, B, C)
- Customisable colours and dimensions
- Human readable text option

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

This project is available under the MIT License.

## References

- [Godot Engine](https://godotengine.org/)
- [Code 39 Specification](https://en.wikipedia.org/wiki/Code_39)
- [Code 128 Specification](https://en.wikipedia.org/wiki/Code_128)

---

Made with ❤️ for the Community
