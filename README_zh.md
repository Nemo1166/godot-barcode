# Godot 条形码插件

中文 | [English](README.md)

一个用于 Godot 引擎的实时条形码生成插件,支持 Code 39 和 Code 128 条形码格式。通过这个用户友好的插件,可以轻松地将条形码功能集成到您的 Godot 项目中。

![screenshot](screenshot.png)

## 特性

- ✅ **多种条形码格式**: 支持 Code 39 和 Code 128 (A, B, C) 标准
- 🎨 **完全可定制**: 调整条形颜色、背景颜色和尺寸
- 📏 **自动缩放**: 条形码自动适配控件大小
- 🔤 **人类可读**: 可选的条形码下方人类可读文本显示
- 🎯 **实时预览**: 在 Godot 编辑器中即时查看更改
- 🛠️ **轻松集成**: 与 Godot 的 UI 系统无缝协作

## 支持的条形码类型

### Code 39

- 支持: 0-9、A-Z 和特殊字符 (-, ., 空格, $, /, +, %)
- 使用场景: 通用用途、库存管理
- 类名: `BarCode39`

### Code 128 A

- 支持: ASCII 0-95 (大写字母、数字、控制字符)
- 使用场景: 高密度编码、物流标签
- 类名: `BarCode128A`

### Code 128 B

- 支持: ASCII 32-127 (大小写字母、数字、符号)
- 使用场景: 通用文本编码
- 类名: `BarCode128B`

### Code 128 C

- 支持: 数字对 (00-99)
- 使用场景: 优化的数字数据编码
- 类名: `BarCode128C`

## 安装

### 方法 1: 使用资源库 (推荐)

1. 打开您的 Godot 项目
2. 转到 **AssetLib** 标签页
3. 搜索 "barcode"
4. 点击 **下载** 然后点击 **安装**
5. 在 **项目 → 项目设置 → 插件** 中启用插件

### 方法 2: 手动安装

1. 下载或克隆此仓库
2. 将 `addons/barcode` 文件夹复制到您项目的 `addons/` 目录中
3. 在 Godot 中,转到 **项目 → 项目设置 → 插件**
4. 在列表中找到 "barcode" 并将其设置为 **启用**

## 使用方法

### 基本设置

1. 在您的场景中,添加一个新节点 (例如 `Control`、`VBoxContainer`)
2. 右键点击该节点并选择 **添加子节点**
3. 搜索以下条形码类型之一:
   - `BarCode39` 用于 Code 39
   - `BarCode128A` 用于 Code 128 A
   - `BarCode128B` 用于 Code 128 B
   - `BarCode128C` 用于 Code 128 C
4. 在检查器中配置条形码属性

### 检查器属性

#### 基本属性

- **Barcode Text**: 要编码的文本 (必须对所选条形码类型有效)
- **Bar Color**: 条形的颜色 (默认: 黑色)
- **Space Color**: 背景/空白颜色 (默认: 白色)
- **Quiet Zone Percentage**: 两侧静区的宽度 (默认: 10%)

#### 人类可读文本属性

- **Enabled**: 显示/隐藏条形码下方的文本
- **Font**: 文本的自定义字体
- **Font Size**: 文本的大小 (默认: 16)

## API 参考

### 基类: `Barcode` (继承自 Control, 抽象类)

#### 属性

| 属性 | 类型 | 默认值 | 描述 |
|----------|------|---------|-------------|
| `barcode_text` | `String` | `""` | 要编码为条形码的文本 |
| `bar_color` | `Color` | `Color.BLACK` | 条形的颜色 |
| `space_color` | `Color` | `Color.WHITE` | 空白/背景的颜色 |
| `quiet_zone_percentage` | `int` | `10` | 静区宽度 (0-100%) |
| `human_readable_enabled` | `bool` | `true` | 在条形码下方显示文本 |
| `human_readable_font` | `Font` | 系统等宽字体 | 可读文本的字体 |
| `human_readable_font_size` | `int` | `16` | 文本的字体大小 |

#### 抽象方法

```gdscript
func _validate_text(text: String) -> bool
```

验证条形码文本的抽象方法。必须在子类中实现。

```gdscript
func _generate_bars() -> void
```

生成条形模式的抽象方法。结果应保存到属性 `_codes` 中。必须在子类中实现。

## 版本历史

### 版本 0.1

- 初始版本发布
- 支持 Code 39
- 支持 Code 128 (A, B, C)
- 可自定义颜色和尺寸
- 人类可读文本选项

## 贡献

欢迎贡献! 请随时提交问题和拉取请求。

## 许可证

本项目采用 MIT 许可证。

## 参考资料

- [Godot 引擎](https://godotengine.org/)
- [Code 39 规范](https://en.wikipedia.org/wiki/Code_39)
- [Code 128 规范](https://en.wikipedia.org/wiki/Code_128)

---

Made with ❤️ for the Community
