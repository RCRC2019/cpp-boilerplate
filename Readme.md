# C++ Boilerplate for VS Code

A ready-to-use C++ development environment template for Visual Studio Code.  
Perfect for students starting new C++ projects — just copy, rename, and code!

## 📦 What's Included

- Preconfigured **build task** (`tasks.json`) – compiles with `g++` and warnings
- **Debugger setup** (`launch.json`) – ready for `gdb` (or `lldb` on macOS)
- **IntelliSense settings** (`c_cpp_properties.json`) – helps code completion
- Sample `main.cpp` in the `src/` folder
- Optional `Makefile` for those who prefer `make`

## 🛠 Prerequisites

1. **Visual Studio Code** – [Download](https://code.visualstudio.com/)
2. **C++ Compiler** (choose one):
   - **Windows**: [MinGW-w64](https://www.msys2.org/) via MSYS2 (install `gcc` and `gdb`)
   - **macOS**: Xcode Command Line Tools (`xcode-select --install`)
   - **Linux**: `build-essential` and `gdb` (e.g., `sudo apt install build-essential gdb`)
3. **VS Code Extensions** (install from the Extensions view):
   - `ms-vscode.cpptools` (C/C++ extension by Microsoft)
   - (Optional) `formulahendry.code-runner` for quick runs

## 🚀 Getting Started

1. **Clone or download** this repository.
2. Open the folder in VS Code (`File > Open Folder...`).
3. Open `src/main.cpp` – you'll see a simple "Hello, World!" program.
4. Press **`Ctrl+Shift+B`** to build the project.  
   The executable `program.exe` (or `program` on Mac/Linux) will be created.
5. Press **`F5`** to start debugging. The program will run and print the message.
6. Set breakpoints by clicking left of the line numbers, then press `F5` again to step through.

## 📁 Project Structure

```text
your-project/
├── .vscode/               # VS Code settings
│   ├── tasks.json         # Build instructions
│   ├── launch.json        # Debugger configuration
│   └── c_cpp_properties.json  # IntelliSense settings
├── src/                   # All your .cpp files go here
│   └── main.cpp           # Example entry point
├── Makefile               # (Optional) make-based build
└── README.md              # This file
```

## ⚙️ Customizing

- **Add more source files**: Just drop `.cpp` files into `src/`. The build task compiles all of them.
- **Change compiler flags**: Edit the `args` array in `.vscode/tasks.json`.
- **Switch to a different C++ standard**: Modify `cppStandard` in `.vscode/c_cpp_properties.json`.
- **Use `make`**: If you prefer, delete `tasks.json` and use the provided `Makefile`. Then run `make` in the terminal.

## ❓ Troubleshooting

- **"g++ is not recognized"** – Compiler not in PATH. Add the compiler's `bin` folder (e.g., `C:\msys64\ucrt64\bin` on Windows) to your system PATH and restart VS Code.
- **Debugger fails to start** – Ensure `gdb` (or `lldb` on macOS) is installed. On macOS, you may need to install `CodeLLDB` extension if `lldb` doesn't work directly.
- **IntelliSense shows errors** – Make sure `c_cpp_properties.json` points to the correct compiler. Also check that you have selected the right configuration (click the language mode in the bottom‑right corner).

## 📄 License

Feel free to use this template for any educational or personal projects. No attribution required.

---

Happy coding! 🎉