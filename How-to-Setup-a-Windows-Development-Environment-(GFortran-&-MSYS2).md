If you want to contribute to `pyhelp` or compile the Fortran source code locally on a Windows machine, you need a compatible Fortran compiler. 

To ensure your local builds behave identically to our GitHub Actions Continuous Integration (CI) servers, we highly recommend using the **MSYS2** distribution of the GNU Compiler Collection (GCC).

Here is the step-by-step guide to installing the toolchain and avoiding common build system conflicts on Windows.

## 1. Install MSYS2

MSYS2 is a software distribution and building platform for Windows that provides modern, native ports of Linux tools.

1. Download the installer from the official website: [msys2.org](https://www.msys2.org/)
2. Run the installer and keep the default installation directory (`C:\msys64`).
3. Once installed, open the **"MSYS2 MSYS"** terminal from your Windows Start menu.

## 2. Update and Install the Toolchain
In the MSYS2 terminal, run the following command to update the package database and base packages:
```bash
pacman -Syu
```

_(Note: If the terminal prompts you to close it during the update, close it, reopen it, and run pacman -Su to finish the update)._

Next, install the 64-bit MinGW GCC and Gfortran compilers:

```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-gcc-fortran
```