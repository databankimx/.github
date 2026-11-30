# Databank IMX LLC

Welcome to the official GitHub organization for **Databank IMX LLC**. Here we publish open, hands-on developer training material for teams building on modern languages and the Hyland OnBase platform.

## License

Our training repositories are released under the [MIT License](https://opensource.org/licenses/MIT) unless noted otherwise in the individual repository.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell the materials in these repositories, subject to the terms of that license.

These repositories are provided for training and reference purposes only. DataBank IMX does not provide warranties, guarantees, maintenance, troubleshooting, implementation assistance, or technical support for this code or its use. Use it in any way permitted by the MIT License, but you are responsible for evaluating, adapting, testing, and supporting any use of it in your own environment.

## What you'll find here

Our public repositories are structured, self-paced training courses. Each one is organized as a progression of lessons with runnable example code, so you can learn by reading and by doing.

## Public repositories

### Tutorial Toolkit

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-setup-utility](https://github.com/databankimx/training-setup-utility) | GUI Installer for DataBank Tutorials | C# | MIT |

### Language Lineup

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-c](https://github.com/databankimx/training-c) | Developer training in C | C | MIT |
| [training-c-plus-plus](https://github.com/databankimx/training-c-plus-plus) | Developer training in C++ | C++ | MIT |
| [training-csharp-and-onbase](https://github.com/databankimx/training-csharp-and-onbase) | C# fundamentals and the OnBase Unity API | C# | MIT |
| [training-java](https://github.com/databankimx/training-java) | Developer training in Java | Java | MIT |
| [training-javascript](https://github.com/databankimx/training-javascript) | Developer training in JavaScript | JavaScript | MIT |
| [training-python](https://github.com/databankimx/training-python) | Developer training in Python | Python | MIT |
| [training-rust](https://github.com/databankimx/training-rust) | Developer training in Rust | Rust | MIT |
| [training-typescript](https://github.com/databankimx/training-typescript) | Developer training in TypeScript (abbreviated) | TypeScript | MIT |

### Solution Strategies

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-authentication](https://github.com/databankimx/training-authentication) | Implementing Authentication in Code | C#, Python, & JavaScript | MIT |
| [training-data-formats](https://github.com/databankimx/training-data-formats) | Working with Data Files | C#, Python, & JavaScript | MIT |
| [training-unit-testing](https://github.com/databankimx/training-unit-testing) | Unit Testing with Fixtures and Mocks | C#, Python, & JavaScript | MIT |

### Modern Methods

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-ai-assisted-coding](https://github.com/databankimx/training-ai-assisted-coding) | AI-Assisted Coding | C#, Python, & JavaScript | MIT |

### Tools of the Trade

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-visual-studio](https://github.com/databankimx/training-visual-studio) | Using Visual Studio | Markdown, C# | MIT |
| [training-vs-code](https://github.com/databankimx/training-vs-code) | Using Visual Studio Code | Markdown, Python | MIT |
| [training-markdown](https://github.com/databankimx/training-markdown) | Using Markdown | Markdown | MIT |
| [training-powershell](https://github.com/databankimx/training-powershell) | Using PowerShell for Commands | PowerShell | MIT |
| [training-git](https://github.com/databankimx/training-git) | Using Git for Source Control | PowerShell | MIT |

### Tutorial Templates

| Repository | Focus | Language | License |
| --- | --- | --- | --- |
| [training-visual-studio-practice](https://github.com/databankimx/training-visual-studio-practice) | Companion template for Visual Studio tutorial | C# | MIT |
| [training-vs-code-practice](https://github.com/databankimx/training-vs-code-practice) | Companion template for Visual Studio Code tutorial | Python | MIT |

## Getting started

There are four methods available to set up a tutorial.

Note: These are currently Windows-only.

### Use the Tutorial Setup Utility

We have provided a GUI setup utility to install prerequisites and configure the lessons for any of the tutorials.

1. Download the utility installer or ZIP file from here [Release v1.0.0](https://github.com/databankimx/training-setup-utility/releases/tag/v1.0.0)
2. Run the installer (or unzip the utility ZIP file - it doesn't require installation) on your PC
3. Follow the steps in the [User Guide](https://github.com/databankimx/training-setup-utility/blob/main/USER-GUIDE.md)

### Full Automation in PowerShell (if you don't have Git currently set up)

This process will install Git and copy the repository to a subfolder of `C:\Development\training` and install all necessary software and extensions for the tutorial's lesson runner.

1. Obtain the desired tutorial's GitHub slug name (part of the URL - `training-ai-assisted-coding`, e.g.)
2. Open PowerShell using "Run as Administrator"
3. Run the script below, replacing `<TUTORIAL>` with the slug from step 1

```bash
# Obtain the load tutorial script
irm https://raw.githubusercontent.com/databankimx/training-shared-template/main/load-tutorial.ps1 -OutFile "$env:TEMP\load-tutorial.ps1"

# Perform automated setup
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\load-tutorial.ps1" -RepoUrl https://github.com/databankimx/<TUTORIAL>.git
```

---

### Automated Setup from Local Repo (assumes you already have Git installed and set up)

In this process, you can pull the existing repository and then run its internal setup script to install all necessary software and extensions for the tutorial's lesson runner.

1. Obtain the desired tutorial's GitHub slug name (part of the URL - `training-ai-assisted-coding`, e.g.)
2. Open PowerShell using "Run as Administrator"
3. If you will use the default base directory `C:\Development\training` run the following:

```bash
# Create the base folder if it doesn't exist yet
New-Item -ItemType Directory -Force -Path C:\Development\training | Out-Null
```

4. To clone the repo, run the script below, replacing `<TUTORIAL>` with the slug from step 1. If you're using a different base directory, replace `C:\Development\training` with your path

```bash
# Go there and clone the tutorial
cd C:\Development\training
git clone https://github.com/databankimx/<TUTORIAL>.git
cd <TUTORIAL>
```

5. If desired, edit the setup configuration, which determines what software will be auto-installed

```bash
# Optional: edit setup.json before installations
notepad setup.json
```

6. Save the configuration if you edited it, then run the setup script

#### If using the default base path, run this:

```bash
# Run the setup
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
```

#### If using a different base path, replace `<BASE_DIR>` with your path and run this:

```bash
# Run the setup
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1 -BaseDirectory <BASE_DIR>
```

---

### Manual Setup from Local Repo

If you want to do everything manually, you can pull the repository and set up software on your own

1. Obtain the desired tutorial's GitHub slug name (part of the URL - `training-ai-assisted-coding`, e.g.)
2. Run the script below, replacing `<TUTORIAL>` with the slug from step 1

```bash
git clone https://github.com/databankimx/<TUTORIAL>.git
```

3. Review README.md and QUICKSTART.md in the repository for instructions for manual setup.

---
