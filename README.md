# WinPE Rust Image Deployment Tool

A lightweight, standalone console application written in **plain Rust** designed to run natively in **Windows PE (Preinstallation Environment)**. It has zero external dependencies (no Visual C++ Runtime or external DLLs required) and provides an interactive wizard to deploy Windows images (`.wim`) onto target disks.

---

## Features

* **Zero Dependencies:** Compiles statically using the MSVC target (`-C target-feature=+crt-static`), allowing it to run smoothly out-of-the-box in barebones Windows PE environments.
* **Automatic Drive & WIM Discovery:** Scans drive roots (`.\`) and `\sources\` folders across all connected drives for `.wim` files.
* **Interactive Image Selection:** Lists available images inside the selected WIM file via DISM and lets you pick the target index.
* **Smart Disk Filtering:** Queries available physical disks using `diskpart` and automatically filters out the source drive where the WIM file resides to prevent accidental formatting.
* **Unattend Support:** Optionally lets you choose an XML answer file from the source directory to automate OOBE setup.
* **Driver Injection:** Lists device-specific folders in `\drivers\` on the selected WIM's disk and optionally installs the selected drivers with `dism /Add-Driver /Recurse` after Windows is applied.
* **WinRE Partition Support:** Automatically creates a dedicated 1024 MB recovery partition, formats it as NTFS, labels it `Windows RE tools`, and assigns the GPT recovery-partition type with the required hidden attribute.
* **Automated Deployment Pipeline:**
   1. Partitions and formats the destination disk (GPT layout: EFI system partition, MSR, NTFS Windows partition, and a 1024 MB Windows Recovery-type partition).
  2. Applies the selected WIM image using `dism /Apply-Image`.
  3. Generates boot files using `bcdboot`.
  4. Copies the selected Unattend XML file to `W:\Windows\Panther\Unattend.xml`.
  5. Optionally injects the selected device's drivers into `W:\` using `dism /Add-Driver /Recurse`.

The recovery partition is created as NTFS with the label `Windows RE tools`, the Microsoft GPT recovery-partition ID, and the recovery hidden attribute. The tool does not apply a separate `WinRE.wim` file.

---

## Prerequisites & Building

1. **Rust MSVC Toolchain:** Ensure you have the standard Windows MSVC toolchain installed (`x86_64-pc-windows-msvc`).
2. **Static Linking Configuration:** Create a file named `.cargo/config.toml` in your project root to ensure it links statically without requiring external CRTs:
   ```toml
   [target.x86_64-pc-windows-msvc]
   rustflags = ["-C", "target-feature=+crt-static"]
   ```
3. **Build Release Binary:**
   ```bash
   cargo build --release
   ```
   The compiled executable will be located at `target\release\windeploy.exe`. Copy this binary onto your WinPE bootable media or network share.

---

## Limitations & Known Disadvantages

While fully functional for standard image deployment workflows, please take note of the following current limitations:

* **Strict WIM File Placement:** WIM files must be located strictly in either the root directory (`.\`) or the `\sources\` folder of a detected drive. Nested sub-folders are not currently scanned.
* **Unattend XML Placement:** XML unattend files **must** reside in the exact same source folder as the selected WIM file to be detected by the app.
* **Driver Folder Placement:** Device-specific driver folders must be located directly below `\drivers\` on the disk containing the selected WIM. Nested folders are handled recursively during DISM injection.
* **WIM Only (No SWM Support):** Split WIM (`.swm`) files are not supported yet; only single monolithic `.wim` archives can be processed.
* **WinRE Image Not Applied Automatically:** The tool creates and prepares a dedicated recovery partition, but does not copy or register a separate `WinRE.wim` image.

---

## User Guide

### 1. Preparing the Bootable Media
Place your compiled executable (e.g., `windeploy.exe`) along with your `.wim` images on a USB drive or WinPE image directory according to the required folder structure:

```text
E:\ (USB Drive Root)
│   windeploy.exe
│   install.wim
│   unattend.xml       <-- Must be in the same directory as install.wim
│
├───drivers\
│       HP_ProBook_450\  <-- INF files and subfolders for this device
│       Dell_Latitude\
│
└───sources\
        custom_win11.wim
        autounattend.xml <-- Must be in the same directory as custom_win11.wim
```

### 2. Running in Windows PE
1. Boot the target machine into **Windows PE**.
2. Navigate to your USB drive letter or network share:
   ```cmd
   D:
   windeploy.exe
   ```

### 3. Step-by-Step Deployment Steps

1. **Select WIM File:** The tool scans all mounted drives and lists available `.wim` files with numbered indexes. Input the number corresponding to your desired image.
2. **Select Image Index:** The app queries the selected WIM using DISM and displays all internal image indexes (e.g., *Windows 11 Pro*, *Windows 11 Enterprise*). Pick the required index.
3. **Select Destination Disk:** The application uses `diskpart` to detect target physical disks. The physical disk hosting your source WIM is automatically excluded to prevent accidental destruction of your deployment media. Select the disk number you wish to format and install Windows on.
4. **Select Unattend XML (Optional):** If any `.xml` files are found in the same folder as the WIM file, they will be listed. Select one to copy to `C:\Windows\Panther\Unattend.xml` or choose `0` to skip.
5. **Select Drivers (Optional):** The tool lists device folders found in `\drivers\` on the selected WIM's disk. Select the number for the target device, or enter `0` or press Enter to skip.
6. **Review Confirmation:** A summary screen displays the WIM, image index, destination disk, unattend file, selected driver folder, and warning.
7. **Confirm Deployment:** Type `YES` to start the GPT partitioning process (including the WinRE recovery partition), apply the WIM, configure boot files, copy the optional answer file, and inject the selected drivers last.

### 4. Driver Injection

Driver packages can be prepared for each device in separate folders on the disk containing the selected WIM:

```text
E:\drivers\
├── HP_ProBook_450\
│   ├── *.inf
│   └── manufacturer subfolders\
└── Dell_Latitude\
    └── *.inf
```

After the Windows WIM is applied and boot files are configured, the wizard asks you to choose one folder or press `0`/`Enter` to skip. If selected, it runs the following operation against the applied Windows installation:

```cmd
dism /Image:W:\ /Add-Driver /Driver:<selected-device-folder> /Recurse
```

The selected folder is shown in the confirmation summary before deployment starts. DISM recursively processes `.inf` driver packages and reports injection errors as deployment failures.

### 5. Rebooting
Once deployment finishes successfully:
1. Remove your WinPE USB drive or bootable installation media.
2. Type `wpeutil reboot` in the WinPE command prompt to restart into your newly installed Windows OS.

---

## License

This project is open-source and available under the [MIT License](LICENSE).