<div align="center">

<img src="./banner.png" alt="RIFT" width="100%">

### Build beautiful interfaces with less code.

A lightweight programming language and editor for building Windows apps with Dear ImGui.

<a href="https://github.com/rift8studio/RIFT/releases"><img src="https://img.shields.io/badge/Download_for_Windows_x64-8957FF?style=for-the-badge" alt="Download RIFT and RIFT Studio for Windows x64"></a>
<a href="./Docs/English/Getting-Started.md"><img src="https://img.shields.io/badge/English-Documentation-8957FF?style=for-the-badge&amp;logo=readme&amp;logoColor=white" alt="English documentation"></a>
<a href="./Docs/Arabic/Getting-Started.md"><img src="https://img.shields.io/badge/Arabic-Documentation-00A67E?style=for-the-badge&amp;logo=readme&amp;logoColor=white" alt="الدليل العربي"></a>

![Version](https://img.shields.io/badge/Version-0.28.0-8957FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Alpha-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Windows-x64-0078D4?style=for-the-badge)
[![Source](https://img.shields.io/badge/Source-Closed-red?style=for-the-badge)](./LICENSE.md)

**[Install](#getting-started) · [First app](#quick-example) · [Showcase](#showcase) · [Learn RIFT](#learn-rift) · [Feedback](#feedback)**

[ابدأ بالعربي](./Docs/Arabic/Getting-Started.md) · [الأمثلة](./Examples) · [تحميل ويندوز](https://github.com/rift8studio/RIFT/releases)

</div>

---

## What is RIFT?

RIFT is an interpreted language for desktop interfaces. Write a window, add a button, and tell it what to do when someone clicks. RIFT handles the Dear ImGui rendering loop.

**RIFT Studio** includes code completion, snippets, a live layout preview, a debugger, and tools to export your app as a Windows executable.

### What's new in 0.28.0 Alpha

- When Studio finds one matching variable for a control, it can fill in `bind` for you. Press **Ctrl+Space** to see all suggestions that match your input.
- Binding errors include examples. Invalid slider ranges come with a suggested fix.
- Preview lets you switch tabs and select multiple items. It also shows the current keyboard shortcut.

[Release notes](./RELEASE-NOTES.md) · [Changelog](./CHANGELOG.md) · [Roadmap](./ROADMAP.md)

## Getting Started

1. Open [Releases](https://github.com/rift8studio/RIFT/releases) and find **RIFT 0.28.0 Alpha** under pre-releases.
2. Under **Assets**, download `RIFT-Setup-0.28.0.exe` and its matching `.sha256` file. The source archives contain the repository files, including documentation and examples.
3. Close any running RIFT apps and run the installer. It includes RIFT Studio and the runtime. You don’t need to install Visual Studio or Python separately.
4. Open **RIFT Studio → Examples → Dashboard.rift** and press **F5**. Click **Add sample** to update the graph.

> **Alpha build** — Features may change. This installer is unsigned. Download it only from the official release and compare its SHA-256 hash with the supplied checksum before opening it.

<details>
<summary>How to check the download on Windows</summary>

Open PowerShell in the folder containing both downloads and run these commands.

```powershell
Get-FileHash .\RIFT-Setup-0.28.0.exe -Algorithm SHA256
Get-Content .\RIFT-Setup-0.28.0.exe.sha256
```

Compare the 64 characters in the first command’s **Hash** column with the first 64 characters in the checksum file. Uppercase and lowercase are equivalent. If the values differ, stop and download both files again. A matching checksum verifies file integrity. It does not verify the publisher’s identity.

</details>

### Create a project

Open a new Command Prompt after installation. Run each command in order.

```bat
rift --version
rift doctor
rift new MyApp
rift run MyApp
```

You should see `RIFT 0.28.0-alpha` and `Installation check passed.` before your first app opens. Close the app, then open the **MyApp** folder in Studio.

## Quick Example

Replace the contents of `MyApp/main.rift` with this code. Save the file and press **F5**.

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

The counter starts at **0**. Click the button twice and it reads **Clicks: 2**.

- `let clicks = 0` creates a variable named `clicks` and gives it a starting value.
- `{clicks}` inserts the current number into the text.
- `onClick` runs the code inside its braces each time you click. The `++` adds one.

**Try it yourself.** Change `clicks++` to `clicks += 5`. Restart the app and click twice. The counter should reach **10**.

### Build an executable

Close the app. From the same Command Prompt, in the folder that contains **MyApp**, run these commands.

```bat
rift build MyApp
MyApp\dist\MyApp.exe --verify
```

Your exported app is at `MyApp\dist\MyApp.exe`. It can run without a separate RIFT installation. Exported scripts are readable, so keep passwords and private keys out of your code. Preserve the bundled license notices when distributing your app.

## Showcase

### RIFT Studio

The editor shows your code and the resulting layout side by side. Press **F5** to test native rendering, shortcuts, and animation.

<p align="center">
  <a href="./Screenshots/Studio.png"><img src="./Screenshots/Studio.png" alt="RIFT Studio showing Dashboard.rift alongside a line graph and an Add sample button" width="100%"></a>
  <br>
  <a href="./Examples/Dashboard.rift">View Dashboard code</a>
</p>

### Built with RIFT

<table>
<tr>
<td width="50%" align="center">
<h3>UI Components</h3>
<img src="./Screenshots/Controls.png" width="100%" alt="Inputs, a checkbox, a slider and a color picker">
<br><br>
<a href="./Examples/Controls.rift">Explore Controls.rift</a>
</td>
<td width="50%" align="center">
<h3>Animation Engine</h3>
<img src="./Screenshots/Motion.png" width="100%" alt="Motion Lab with an animated circle and a progress bar">
<br><br>
<a href="./Examples/MotionLab.rift">Explore MotionLab.rift</a>
</td>
</tr>
<tr>
<td width="50%" align="center">
<h3>Responsive Layouts</h3>
<img src="./Screenshots/Responsive.png" width="100%" alt="A toolbox that rearranges buttons as you resize the window">
<br><br>
<a href="./Examples/Responsive.rift">Explore Responsive.rift</a>
</td>
<td width="50%" align="center">
<h3>Multi-Window Support</h3>
<img src="./Screenshots/TwoWindows.png" width="100%" alt="Two windows sharing a score">
<br><br>
<a href="./Examples/TwoWindows.rift">Explore TwoWindows.rift</a>
</td>
</tr>
</table>

<p align="center">
  <a href="./Examples"><img src="https://img.shields.io/badge/Browse_All_Examples-8957FF?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Browse all examples"></a>
</p>

## Features

| Feature | What you can do |
|---|---|
| RIFT Studio | Open project folders, edit files, and use syntax highlighting, snippets, and completion. |
| Live Preview | Check layouts as you type and try supported controls. |
| Hot Reload | See supported changes in your running application when you save. |
| Debugger | Set breakpoints, step through code, and inspect variables. |
| Layouts | Arrange widgets in rows, columns, and responsive grids. |
| Multiple windows | Share data between windows in the same app. |
| Custom widgets | Define a component once and reuse it with different parameters. |
| Styling and drawing | Customize colors, borders, rounded corners, and shapes. |
| Animation | Animate position and color over time. |
| Export | Build a Windows executable or export a portable folder. |

## Learn RIFT

Try each code block separately in a `.rift` file. Run it with **F5**. For examples that use `print`, look in Studio’s **Output** panel.

### Variables and data types

A variable gives a value a name so you can use it again. Start with **`let`**. RIFT works out the type from the value you give it.

```rift
let name = "Fahd"
let age = 18
let price = 19.99
let enabled = true
let accent = #8053FF
```

You can also write the types yourself. These declarations describe the same five values.

```rift
string name = "Fahd"
int age = 18
float price = 19.99
bool enabled = true
color accent = #8053FF
```

| Keyword | Meaning | Example |
|---|---|---|
| `let` | Create a variable and infer its type | `let score = 100` |
| `int` | Whole number | `int age = 18` |
| `float` | Decimal number | `float speed = 1.5` |
| `string` | Text in quotes | `string name = "RIFT"` |
| `bool` | True or false | `bool enabled = true` |
| `color` | Hexadecimal color | `color accent = #8053FF` |
| `const` | Declare a value you cannot reassign | `const maxScore = 100` |

### Changing variables

Use `=` to replace the value, `+=` to add an amount, and `++` to add one.

```rift
let score = 0
score = 10
score += 5
score++
print(score)
```

The output is **16**.

### Constants

Use `const` for values that should stay the same throughout your program.

```rift
const appName = "My Application"
const maxHealth = 100
```

### Conditions

Change `true` to `false` to see the other message.

```rift
let enabled = true

if enabled {
    print("Enabled")
} else {
    print("Disabled")
}
```

### Functions

A function groups instructions under a name. Calling `greet("World")` prints **Hello World**.

```rift
func greet(name) {
    print("Hello {name}")
}

greet("World")
```

### Loops

Use `repeat` to run the same instructions a fixed number of times.

```rift
repeat 5 {
    print("Hello RIFT")
}
```

### Interactive UI

`bind = volume` connects the slider to the variable. Moving the slider updates the number in the text.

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

| Language | Getting started |
|---|---|
| 🇬🇧 English | [Start learning](./Docs/English/Getting-Started.md) |
| 🇰🇼 العربية | [ابدأ التعلم](./Docs/Arabic/Getting-Started.md) |

### Learning path

1. Learn variables, data types, and operators.
2. Practice conditions, functions, and loops.
3. Create windows, add controls, and bind them to variables.
4. Arrange your layout and customize your theme.
5. Add drawing and animation.
6. Debug in Studio and export your application.

**[Browse all documentation](./Docs)**

## System Requirements

| Component | Requirement |
|---|---|
| Operating system | Windows x64 |
| Graphics | DirectX 11 compatible |
| Studio interface | Microsoft Edge or your default browser |

## Roadmap and Feedback

See the [roadmap](./ROADMAP.md) for planned improvements and the [changelog](./CHANGELOG.md) for previous changes.

[Report a bug](https://github.com/rift8studio/RIFT/issues/new/choose) · [Request a feature](https://github.com/rift8studio/RIFT/issues/new/choose)

Choose an English or Arabic form. For bugs, include your RIFT version, Windows version, the smallest example that reproduces the issue, and what you expected to happen. Remove any personal data before posting.

## License

RIFT and RIFT Studio are **free to use for personal and commercial development** under the [RIFT license](./LICENSE.md). You can sell applications you create without paying RIFT Studio royalties or sharing your revenue.

The language engine and editor are closed source. This repository contains documentation, example scripts, screenshots, and release information.

RIFT uses [Dear ImGui](https://github.com/ocornut/imgui) by Omar Cornut and contributors. Studio includes an embedded Python runtime. See [third-party notices](./NOTICE.md) for licensing details.

---

<div align="center">

<img src="./logo.png" alt="RIFT Logo" width="100">

**Create more. Write less.**

Created by **Fahd**

© 2026 RIFT Studio. All rights reserved.

</div>
