# ConsoleUtils

A lightweight C++ static library for Windows console applications — providing ANSI color control, cursor manipulation, and ASCII box-drawing utilities through a clean, static interface.

---

## Features

- **256-Color ANSI Support** — Set foreground and background colors using the full 256-color ANSI palette (Windows 10+)
- **Cursor Control** — Show, hide, and move the cursor to any (x, y) position
- **Console Management** — Clear screen, set full console background color
- **Box Drawing** — Draw single-line and double-line rectangles at any position
- **Virtual Terminal Enablement** — One-call setup to enable ANSI escape sequence processing on Windows
- **Extensible Credits** — Virtual `showCredits()` method you can override in subclasses

---

## Requirements

- Windows 10 or later (required for ANSI/VT processing via `ENABLE_VIRTUAL_TERMINAL_PROCESSING`)
- Visual Studio (MSVC) or any Windows-compatible C++ compiler
- C++11 or later

---

## Integration (Visual Studio)

This is a **static library** — you need to reference it and point the compiler to its headers.

**Step 1 — Reference the library**

In your main project:
`Project Properties → Linker → Input → Additional Dependencies`
Add the path to `ConsoleUtils.lib`

Or right-click your solution → *Add → Reference* → select the ConsoleUtils project.

**Step 2 — Add the include path**

`Project Properties → C/C++ → General → Additional Include Directories`

Add:
```
$(SolutionDir)..\Libraries\ConsoleUtils
```

**Step 3 — Include the header**

```cpp
#include "ConsoleUtils.h"
```

> **Common Errors**
> - `unknown identifier` → missing include path (Step 2)
> - `unresolved external` → missing library reference (Step 1)

---

## Usage

### Initial Setup

Call this **once** at program startup to enable ANSI escape processing:

```cpp
ConsoleUtils::enableVirtualTerminal();
```

---

### Colors

Uses the `ConsoleColor` enum (values 0–15) or any integer in the 256-color ANSI range.

```cpp
ConsoleUtils::setForegroundColor(ConsoleColor::BrightCyan);
ConsoleUtils::setBackgroundColor(ConsoleColor::Black);
ConsoleUtils::setColor(ConsoleColor::White, ConsoleColor::Blue); // fg + bg together
ConsoleUtils::setDefaultColor();                                 // reset to terminal default
```

Set the entire **console window** background (uses Windows API, limited to 16 colors):

```cpp
ConsoleUtils::setConsoleBackgroundColor(ConsoleColor::Blue, ConsoleColor::White);
```

---

### Cursor

```cpp
ConsoleUtils::hideCursor();
ConsoleUtils::showCursor();
ConsoleUtils::moveCursor(10, 5);   // move to column 10, row 5
```

---

### Console

```cpp
ConsoleUtils::clearConsole();   // equivalent to system("cls")
```

---

### Drawing Rectangles

```cpp
// Single-line box: ┌─┐ │ │ └─┘
ConsoleUtils::DrawRectangle(5, 3, 30, 10);           // x, y, width, height

// Double-line box: ╔═╗ ║ ║ ╚═╝
ConsoleUtils::DrawDoubleLineRectangle(5, 3, 30, 10);
```

---

### ConsoleColor Enum Reference

| Name | Code | | Name | Code |
|---|---|---|---|---|
| Black | 0 | | BrightBlack | 8 |
| Red | 1 | | BrightRed | 9 |
| Green | 2 | | BrightGreen | 10 |
| Yellow | 3 | | BrightYellow | 11 |
| Blue | 4 | | BrightBlue | 12 |
| Magenta | 5 | | BrightMagenta | 13 |
| Cyan | 6 | | BrightCyan | 14 |
| White | 7 | | BrightWhite | 15 |

For the full 256-color palette: `16–231` = 6×6×6 color cube, `232–255` = grayscale ramp.

---

## Example

```cpp
#include "ConsoleUtils.h"
#include <iostream>
using namespace std;

int main() {
    ConsoleUtils::enableVirtualTerminal();
    ConsoleUtils::setConsoleBackgroundColor(0, 7);
    ConsoleUtils::clearConsole();
    ConsoleUtils::hideCursor();

    ConsoleUtils::setForegroundColor(ConsoleColor::BrightCyan);
    ConsoleUtils::DrawDoubleLineRectangle(2, 1, 36, 5);

    ConsoleUtils::moveCursor(4, 3);
    ConsoleUtils::setForegroundColor(ConsoleColor::BrightWhite);
    cout << "  ConsoleUtils — Ready";

    ConsoleUtils::setDefaultColor();
    ConsoleUtils::showCursor();
    return 0;
}
```

---

## Extending

`showCredits()` is declared `virtual`, so you can subclass `ConsoleUtils` and override it:

```cpp
class MyApp : public ConsoleUtils {
public:
    void showCredits() override {
        std::cout << "MyApp v2.0 — Built by me\n";
    }
};
```

---

## Notes

- ANSI escape codes follow the **ANSI X3.64 / ECMA-48 / ISO 6429** standard
- `enableVirtualTerminal()` sets `ENABLE_VIRTUAL_TERMINAL_PROCESSING` on `STD_OUTPUT_HANDLE` — call it once, it persists for the lifetime of the console
- `setConsoleBackgroundColor()` uses the Windows Console API and is limited to 16 colors; use `setBackgroundColor()` for the full 256-color range

---

## Author

**Jawad Ahmed**
