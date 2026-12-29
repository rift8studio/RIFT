<div align="center">

<img src="./banner.png" alt="RIFT" width="100%">

<br>
<br>

### Build beautiful interfaces with less code.

A lightweight programming language designed specifically for Dear ImGui.

<a href="./Docs/English/Getting-Started.md">
  <img src="https://img.shields.io/badge/English-Documentation-8957FF?style=for-the-badge&logo=readme&logoColor=white">
</a>
<a href="./Docs/Arabic/Getting-Started.md">
  <img src="https://img.shields.io/badge/Arabic-Documentation-00A67E?style=for-the-badge&logo=readme&logoColor=white">
</a>

<br>
<br>

![Version](https://img.shields.io/badge/Version-0.27.0-8957FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Preview-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge)
![License](https://img.shields.io/badge/Source-Closed-red?style=for-the-badge)

**[Releases](https://github.com/rift8studio/RIFT/releases) · [Report a Bug](https://github.com/rift8studio/RIFT/issues) · [Request a Feature](https://github.com/rift8studio/RIFT/issues)**

</div>

---

## What is RIFT?

RIFT is a lightweight, interpreted programming language created to make desktop UI development simple, accessible, and enjoyable.

Built around Dear ImGui, RIFT allows developers to create interactive desktop applications using clean and readable syntax.

RIFT comes with its own dedicated code editor, **RIFT Studio**.

> Designed for beginners. Built for creativity.

## Showcase

Explore what you can build with RIFT.

### RIFT Studio

Write code, preview interfaces, and build desktop applications in one place.

<p align="center">
  <img src="./Screenshots/Studio.png" alt="RIFT Studio" width="100%">
</p>

<p align="center">
  <a href="./Examples/Dashboard.rift">View Dashboard Code</a>
</p>

### Built with RIFT

<table>
  <tr>
    <td width="50%" align="center">
      <h3>UI Components</h3>
      <img src="./Screenshots/Controls.png" width="100%" alt="UI Components">
      <br><br>
      <a href="./Examples/Controls.rift">View Code</a>
    </td>
    <td width="50%" align="center">
      <h3>Animation Engine</h3>
      <img src="./Screenshots/Motion.png" width="100%" alt="Animation Engine">
      <br><br>
      <a href="./Examples/MotionLab.rift">View Code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <h3>Responsive Layouts</h3>
      <img src="./Screenshots/Responsive.png" width="100%" alt="Responsive Layouts">
      <br><br>
      <a href="./Examples/Responsive.rift">View Code</a>
    </td>
    <td width="50%" align="center">
      <h3>Multi-Window Support</h3>
      <img src="./Screenshots/TwoWindows.png" width="100%" alt="Multi-Window Support">
      <br><br>
      <a href="./Examples/TwoWindows.rift">View Code</a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="./Examples">
    <img src="https://img.shields.io/badge/Browse_All_35_Examples-8957FF?style=for-the-badge&logo=github&logoColor=white" alt="Browse All Examples">
  </a>
</p>

---

## Quick Example

Create your first interactive application in just a few lines.

```rift
let clicks = 0

window "My First App" {
    size = 420, 280
    background = #161620

    text "Welcome to RIFT"
    text "Clicks: {clicks}"

    button "Click Me" {
        width = 200
        height = 45
        radius = 12
        color = #8053FF

        onClick {
            clicks++
        }
    }
}
```

## Features

| Feature | Description |
|---------|-------------|
| Simple Syntax | Clean and beginner-friendly code |
| Dear ImGui | Integrated desktop UI rendering |
| RIFT Studio | Dedicated code editor |
| Live Preview | Preview interface changes while coding |
| Hot Reload | Update applications during development |
| Responsive Layouts | Flexible grids, rows and columns |
| Multi-Window | Create multiple connected windows |
| Animations | Built-in transitions and animations |
| Custom Widgets | Create reusable UI components |
| Themes | Customize colors and appearance |
| Debugger | Inspect variables and step through code |
| EXE Export | Package applications for Windows |

## RIFT Studio

RIFT Studio is the official development environment for RIFT.

- Syntax highlighting
- Code completion
- Code snippets
- Live UI preview
- Integrated debugger
- Project management
- Built-in examples
- Application export

## Getting Started

The public installer is currently being prepared.

Once available, download RIFT from the official Releases page and install it on your computer.

### Create a project

```bash
rift new MyApp
```

### Run your project

```bash
rift run MyApp
```

### Build an executable

```bash
rift build MyApp
```

### Check your installation

```bash
rift doctor
```

## Learn RIFT

### Variables & Data Types

Variables allow you to store and reuse information in your application.

RIFT supports automatic type inference and explicit data types.

#### Automatic Variables — let

The `let` keyword creates a variable and automatically determines its type from the assigned value.

```rift
let name = "Fahd"
let age = 18
let price = 19.99
let enabled = true
let accent = #8053FF
```

You don't need to specify the data type manually.

#### Explicit Data Types

You can also specify the type yourself.

```rift
string name = "Fahd"
int age = 18
float price = 19.99
bool enabled = true
color accent = #8053FF
```

#### Data Types Reference

| Keyword | Description | Example |
|---------|-------------|---------|
| `let` | Automatically detects the data type | `let score = 100` |
| `int` | Whole numbers | `int age = 18` |
| `float` | Decimal numbers | `float speed = 1.5` |
| `string` | Text values | `string name = "RIFT"` |
| `bool` | True or false values | `bool enabled = true` |
| `color` | Hexadecimal colors | `color accent = #8053FF` |
| `const` | A value that cannot be reassigned | `const maxScore = 100` |

#### Changing Variables

Use the assignment operator to update a variable.

```rift
let score = 0

score = 10
score += 5
score++

print(score)
```

Output:

```text
16
```

#### Constants

Use `const` when a value should remain unchanged.

```rift
const appName = "My Application"
const maxHealth = 100
```

#### Using Variables in UI

```rift
let username = "Fahd"
let clicks = 0

window "Welcome" {
    text "Hello {username}"
    text "Clicks: {clicks}"

    button "Click Me" {
        onClick {
            clicks++
        }
    }
}
```

> **Beginner Tip:** Start with `let` to keep your code simple. Use explicit types when you need more control over your variables.

### Conditions

```rift
let enabled = true

if enabled {
    print("Enabled")
} else {
    print("Disabled")
}
```

### Functions

```rift
func greet(name) {
    print("Hello {name}")
}

greet("World")
```

### Loops

```rift
repeat 5 {
    print("Hello RIFT")
}
```

### Interactive UI

```rift
let volume = 50

window "Settings" {
    size = 400, 250

    slider "Volume" {
        bind = volume
        min = 0
        max = 100
    }

    text "Volume: {volume}%"
}
```

## Documentation

Learn RIFT from scratch with step-by-step tutorials, practical examples and exercises.

| Language | Getting Started |
|----------|-----------------|
| 🇬🇧 English | [Start Learning](./Docs/English/Getting-Started.md) |
| 🇰🇼 العربية | [ابدأ التعلم](./Docs/Arabic/Getting-Started.md) |

### Learning Path

- Language Fundamentals
- Variables and Data Types
- Operators and Conditions
- Functions and Loops
- Windows and Components
- Layouts and Positioning
- Styling and Themes
- Drawing and Animations
- RIFT Studio and Debugging
- Application Export

**[Browse All Documentation →](./Docs/README.md)**

## System Requirements

| Requirement | Supported |
|-------------|-----------|
| Operating System | Windows x64 |
| Graphics | DirectX 11 compatible |
| Editor | RIFT Studio |
| Language | RIFT |

## Roadmap

- [x] Language interpreter
- [x] Dear ImGui integration
- [x] RIFT Studio
- [x] Custom widgets
- [x] Animation system
- [x] Multi-window support
- [x] Standalone EXE export
- [ ] Public installer
- [ ] Advanced code intelligence
- [ ] Public documentation website
- [ ] Performance improvements
- [ ] Public beta
- [ ] Stable 1.0 release

## Feedback

RIFT is currently under active development.

Found a bug or have an idea?

- [Report a bug](https://github.com/rift8studio/RIFT/issues/new)
- [Suggest a feature](https://github.com/rift8studio/RIFT/issues/new)

Please include your RIFT version, Windows version, and a minimal code example when reporting bugs.

## Third-Party Libraries

RIFT uses [Dear ImGui](https://github.com/ocornut/imgui) by Omar Cornut and contributors.

Third-party components remain subject to their respective licenses.

## License

RIFT and RIFT Studio are proprietary, closed-source software.

RIFT is intended to be free to use, subject to its software license terms.

This repository provides public documentation, examples, release information, and community support.

The source code of the RIFT engine and RIFT Studio remains private.

---

<div align="center">

<img src="./logo.png" alt="RIFT Logo" width="100">

**Create more. Write less.**

Created by **Fahd**

© 2026 RIFT Studio. All rights reserved.

</div>
