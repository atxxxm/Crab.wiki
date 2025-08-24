 Crab: A tool for building projects in C/C++

## Introduction

Crab is a simple and convenient tool for creating, building and managing projects in C and C++ languages. It is designed to automate typical development tasks such as creating a project structure, compiling, running, and cleaning build artifacts. Crab is inspired by tools like Cargo (from Rust) and is focused on minimalism and convenience.

Crab supports:
- Create projects with a basic template.
- Build in debug and release modes.
- Work with modules (subprojects).
- Build static and dynamic libraries.
- Dependency management (including dependency tree).
- Automatic detection of compilers (gcc, g++, clang).

**Important:* Crab is not a full-fledged build system like CMake or Make. It is suitable for small and medium-sized projects where simplicity is required.

## Requirements

- **Operating system:* Crab only works on Linux. Support for other operating systems is not planned in the current version.
- **Compilers:** Installed gcc/g++ or clang for C/C++.
- **Dependencies:** Git (optional, for repository initialization).
- **Installation:** Download the executable file from the Crab repository. Alternatively, clone the repository and build it manually: `git clone https://github.com/atxxxm/Crab && cd Crab && cargo build --release`.

## Team Guide
Crab uses a CLI interface. The main command is 'crab <command> [options]'. All available commands are described below.

### 1. Creating a new project: `crab new <name> [options]`
Creates a new project in a separate directory.

- **Required arguments:**
  - `name': The name of the project (must be valid: alphanumeric characters, `_` or `-`, not starting with `-`, length up to 50 characters).

- **Options:**
- `--git` or `-g`: Initialize the Git repository (add .gitignore to ignore the build directory).
  - `--lang <lang>` or `-l <lang>`: The project language (`c` or `cpp', default is `cpp`).
  - `--cli`: Use a template with support for CLI arguments (argc/argv in main).

**Example:**  
`crab new myproject --git --lang c --cli`  
Creates the 'myproject` directory with the `src/main.c` file, configuration, and Git repository.

### 2. Initialization of the project: `crab init`
Initializes the project in the current directory. Creates the configuration file `config.toml'.  
**Example:** `crab init`  
Use it in an empty folder or an existing project to add Crab support.

### 3. Project build: 'crab build [sub-command]`
Builds a project. By default— it is in debug mode.

- **Sub-commands:**
- `debug` (or `d`): Build in debug mode (with debugging information).
  - `release` (or `r`): Build in release mode (optimized).
  - `module <name>` (or `m <name>`): Build a specific module.
    - Option: `--release` or `-r`: Build the module in release mode.
  - `lib <mode>` (or `l <mode>`): Library build.
    - `mode': `static' (static .a) or `dynamic' (dynamic .so).

**Examples:**  
- `crab build' — Debug build.  
- `crab build release` — Release-build.  
- `crab build module mymod -r' — Release-build of the `mymod` module.  
- `crab build lib static' — Build a static library.

The build artifacts are saved in the 'crb` directory (for example, `crb/debug/bin/` for binaries).

### 4. Launch: `crab run [options]`
Launches the assembled binary or module.

- **Options:**
  - `--release` or `-r': Running in release mode (debug by default).
  - `--module <name>`: Launching a specific module instead of the main binary.
  - `--gdb': Running under GDB (debugger).
  - `--valgrind': Running under Valgrind (to check memory).
  - Arguments: Pass any arguments after the options (for example, `crab run arg1 arg2`).

**Examples:**  
- `crab run' — Running the debug binary.  
- `crab run -r --module mymod arg1` — Release-running the module with an argument.  
- `crab run --gdb' — Debug with GDB.

### 5. Cleaning: `crab clean [sub-command]`
Cleans up assembly artifacts.

- **Sub-commands:**
  - `all` (or `a`): Clear the entire build directory (`crb`).
  - `debug` (or `d`): Clear the debug directory.
  - `release` (or `r`): Clear the release directory.
  - `module <name>` (or `m <name>`): Clear the module.
  - `lib` (or `l`): Clear the library directory.

**Example:** 'crab clean debug' — Cleaning debug artifacts.

### 6. Working with modules: 'crab module [sub-command]`
Management of modules (subdirectories with code that are assembled separately).

- **Sub-commands:**
- `add <name>` (or `a <name>`): Add a module (the directory must exist in `src/`).
  - `remove <name>` (or `r <name>`): Remove the module from the config and clean up the artifacts.

**Example:** `crab module add mymod` — Adds the `mymod` module (if there is `src/mymod/`).

### 7. Configuration: 'crab conf set [options]`
Changing the settings in `config.toml'.

- **Options:**
- `--lang <lang>`: Set the language ('c` or `cpp`).
  - `--compiler <compiler>`: Install the compiler ('gcc`, `g++` or `clang').

**Example:** `crab conf set --lang c --compiler gcc` — Will change the language to C and the compiler to gcc.

###8. Dependency tree: `crab tree`
Outputs a dependency tree (#include) for the project files. Useful for analyzing the structure of the code.

## Working with the configuration

The configuration is stored in the file `config.toml` in the root of the project. Crab automatically creates and updates it. You can edit manually, but use the `conf` command for basic changes to avoid mistakes.

### The structure of `config.toml`

- **[project]**: Information about the project.
  - `name': The name of the project.
  - `version': Version (default is "0.0.1").
- `created`: The year of creation.

- **[settings]**: Build settings.
  - `lang`: "c" or "c++".
  - `compiler': "gcc", "g++" or "clang".
  - `source_dir': The source directory (default is "src").
  - `header_dir': A directory with headers (by default "include").

- **[files]**: List of files to build (key: file name, value: "on" to enable). Crab updates automatically, but you can set "off" to ignore it.

- **[libraries]**: Paths to external libraries.
  - `path': An array of strings with paths (for example, ["/usr/local/lib/mylib"]). Crab tries to find it automatically, but specify manually for non-standard ones.

- **[module]**: Modules.
  - Key: The name of the module.
  - Value: An object with `path` (directory path), `dependencies' (list of files) and `output_name' (name of the output file, optional).

**Tips:**
- After changes in the config, rebuild the project ('crab build').
- For external libraries, Crab searches for #include and tries to find paths automatically (in /usr/include, etc.). If it does not find it, specify it in `libraries.path'.
- Build logs are stored in 'crb/crab.log` for debugging.

## Restrictions and Tips

 Crab does not support cross-compilation or complex dependencies (use CMake for this).
- For large projects, combine with Make or other tools.
- If errors occur, check the logs in `crb/crab.log'.
- Update Crab regularly for fixes.

If you have any questions, check out the repository: https://github.com/atxxxm/Crab .