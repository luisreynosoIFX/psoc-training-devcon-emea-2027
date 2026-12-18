# PSOC™ Edge Zephyr Training: Pre-work Setup Guide

By the end of this guide, you will have:

- **Workbench for Zephyr**, a Visual Studio Code extension, installed with its tools.
- The training source code and compiler on your laptop.
- The workspace configured to program the kit in class.
- The PSOC™ Edge dashboard application **built successfully**.


## Before you start

| You need | Details |
|---|---|
| Laptop | Windows 10 or 11, 64-bit, with your normal (non-administrator) account |
| Free disk space | At least **10 GB** on the drive you'll use |
| Time | Allow **1–2 hours**, mostly for downloads. |
| Network | A reliable connection. Avoid hotel or guest Wi-Fi if you can. |
| Visual Studio Code | Any recent version. If you don't have it, install the **User Installer** for Windows x64 from [code.visualstudio.com](https://code.visualstudio.com/Download). |
| ModusToolbox™ Programming Tools 1.9 or newer | Needed to program the board. See Step 5. |

**Keep your existing tools.** You don't need to uninstall or change Python, ModusToolbox™, Git, or J-Link. You'll use a separate VS Code profile for Zephyr and a dedicated Python environment for the training workspace.

**Use the training repository and SDK version shown below.** The repository selects the Zephyr revision and libraries tested with the lab. Don't substitute a Zephyr template or release offered by Workbench.

### Choose your folders

Use **short paths with no spaces**. Zephyr builds create very deep folder trees, and long Windows paths can cause build errors. Put the workspace and SDK under the same parent folder:

| Purpose | Folder |
|---|---|
| Training workspace | `C:\IFX_Zephyr\devcon2027` |
| Compiler (Zephyr SDK) | `C:\IFX_Zephyr\sdk` |

Create the `C:\IFX_Zephyr` folder now in File Explorer. If you can't write to `C:\`, use `D:\IFX_Zephyr` instead and use it consistently wherever this guide shows `C:\IFX_Zephyr`. Don't make the folder names longer than shown.

### Copying commands

Copy commands from the code blocks and run them in the Workbench terminal you open in Step 4. Don't copy the `PS C:\...>` prompt or example output.

## Step 1. Create a clean Zephyr profile and install Workbench

### A. Create an empty profile

If a project is open in VS Code, select **File → Close Folder** or **File → Close Workspace**, whichever appears. If you want to keep the project open, use **File → New Window** instead. If no project is open, skip this.

1. Select **Manage (bottom-left gear) → Profile → Profile → New Profile**.
2. Name it **Zephyr** (or use another unique name as preferred). Set **Copy from** to **None**, leave **Contents** unchanged, and select **Create**.
3. Hover over **Manage** to confirm the new profile is active. Before installing Workbench, check that **Extensions** (Ctrl+Shift+X) shows nothing for `@installed` and that **Preferences: Open User Settings (JSON)** in the Command Palette shows no custom settings (an empty `{}` is fine).

If the profile isn't active or isn't empty, see [Getting help](#getting-help) before installing Workbench.

### B. Install Workbench in the new profile

1. With the training profile active, open **Extensions** (Ctrl+Shift+X).
2. Search for **Workbench for Zephyr**. Check that the publisher is **Ac6**.
3. Select **Install**, and let VS Code install any dependencies Workbench requires. Don't select **Apply Extension to all Profiles** or install ModusToolbox™ extensions in this profile.

When Workbench finishes installing, a notification offers to install the host tools. Continue directly to Step 2.

## Step 2. Install the host tools

1. In the Workbench notification, select **Install Host Tools**. If you already dismissed it, select the **Workbench for Zephyr** icon in the left Activity Bar, then select **Install Host Tools** in the panel.
2. Wait for installation to finish in the terminal.
3. Open **Host Tools Manager** and select **Verify host tools**.

**Expected:** the host tools are available, with no installation failures.

Workbench may retry a download from the Ac6 mirror after a checksum warning. If the retry succeeds, continue. If it fails, stop and send us the error; don't disable checksum checking.

## Step 3. Download the training workspace

This step downloads the Zephyr source code, libraries, and training labs. Allow several minutes; the exact time depends on your connection.

1. In the Workbench sidebar, choose **Initialize workspace** to open **Add West Workspace**.
2. Fill in the top of the form:

   | Field | Value |
   |---|---|
   | Source location | **Repository** (not From template) |
   | Path | `https://github.com/ClarkJ-Infineon/devcon-training` |
   | Revision | Click the refresh icon beside the dropdown, then choose **`main`** |
   | Manifest | Leave empty |

3. Expand **Advanced options** and set the checkboxes as shown below:

   | Option | Selection |
   |---|---|
   | Enable Rust | Leave unchecked |
   | Create a dedicated Python venv for this workspace | Make sure it's checked |
   | Fetch west blobs | Leave unchecked; you'll fetch the flash file in Step 6 |

4. Set **Location** to `C:\IFX_Zephyr` and **Subfolder** to `devcon2027`.
5. Check that the destination is `C:\IFX_Zephyr\devcon2027`, then select **Import**.
6. If Visual Studio Code asks whether you trust the workspace authors, confirm that the workspace is `C:\IFX_Zephyr\devcon2027`, then select **Trust**.

**If Workbench reports** *Fail to execute west init command* because `cmake.enableAutomaticKitScan` is not a registered configuration, dismiss that specific error, then verify the workspace in Step 4. Workbench is trying to write an optional CMake Tools setting after the west import. Don't install CMake Tools or re-import just to clear this message.

When the import finishes, `C:\IFX_Zephyr\devcon2027` contains these folders:

```text
.venv
.west
devcon-training
modules
zephyr
```

**If the import fails for another reason:** check your connection and see [Getting help](#getting-help). Don't delete the workspace before sending the error message.

## Step 4. Open a Workbench terminal and check it

In the Workbench sidebar, right-click the **`devcon2027`** workspace and choose **Open Terminal**. This terminal uses the training workspace's Python environment. Use it for the commands below.

Run:

```powershell
Set-Location C:\IFX_Zephyr\devcon2027
west topdir
(Get-Command python).Source
python --version
```

**Expected:**

| Line | Should show |
|---|---|
| `west topdir` | `C:/IFX_Zephyr/devcon2027` |
| Python location | `C:\IFX_Zephyr\devcon2027\.venv\Scripts\python.exe` |
| Python version | `Python 3.13.5` with the tested Workbench release |

**If Python shows a different location**, for example a path containing `.zinstaller`, the workspace environment wasn't selected:

1. Close the terminal.
2. Right-click the `devcon2027` workspace, then select **Manage venv** > **Create/Recreate Dedicated venv**.
3. Open a new Workbench terminal and repeat the check.

If the Python path is correct but the version differs, send us the three lines of output. Don't install a different Python yourself.

## Step 5. Check the programming tool

You'll program the board with Infineon's **ModusToolbox™ Programming Tools**, version **1.9 or newer**. If you're unsure what you have, search for **ModusToolbox™ Programming Tools** in Windows' list of installed apps.

- **You already have version 1.9 or newer:** continue to Step 6. Don't reinstall it or remove older versions.
- **You don't have it, or you only have older versions:** install the latest **ModusToolbox™ Programming Tools** from the [Infineon Developer Center](https://softwaretools.infineon.com/tools). You need an Infineon account.

You don't need SEGGER J-Link for this training. The kit has a built-in KitProg3 programmer.

## Step 6. Finish setting up the workspace

In the same Workbench terminal, run:

```powershell
west devcon-setup
```

This command comes with the training files. It takes about a minute and does four things:

1. Installs the Python packages the build needs.
2. Applies three training fixes to the graphics library.
3. Downloads and verifies the file needed to program the kit.
4. Configures the workspace to use the newest installed version of Programming Tools (1.9 or newer) that supports the kit.

**Expected:** `4/4 Board programmer` reports `Using ModusToolbox Programming Tools` with the selected version. You're done when you see `=== Setup complete`. If it stops with an error, see [Getting help](#getting-help). It's safe to run again.

If it asks you to accept a license, **don't accept**. Stop and contact us.

## Step 7. Install the compiler

1. In the Workbench sidebar, choose **Import Toolchain**.
2. In the **Add Toolchain** form, work from top to bottom:

   | Field | Selection |
   |---|---|
   | Toolchain family | **Zephyr SDK** (not ARM GNU Toolchain) |
   | Source | **Official** |
   | Destination | **Custom location** |
   | SDK Type | **Minimal** |
   | Version | **v1.0.1** |
   | Include LLVM/Clang toolchain | Leave unchecked |
   | arm | Check **arm** only; leave all other architectures unchecked |
   | Location | `C:\IFX_Zephyr\sdk` |

3. Select **Import**.

Workbench shows a progress percentage that disappears when installation finishes. It doesn't open a terminal log. **Expected:** **Zephyr SDK 1.0.1** with the **arm** toolchain appears in the Workbench **Toolchains** view.

## Step 8. Add the dashboard application

You'll see boards from many vendors in the list. That's normal: Zephyr includes board definitions for many vendors, even though this workspace downloads only the libraries needed for the training.

1. In the Workbench sidebar, choose **Add Application**.
2. In the **Add Application** form, work from top to bottom:

   | Field | Selection |
   |---|---|
   | Select West Workspace | `devcon2027` |
   | Select Toolchain | `zephyr-sdk-1.0.1` |
   | Select Board | `kit_pse84_eval/pse846gps2dbzc4a/m55` |
   | New or existing application? | **Import existing application** |
   | Project Location | `C:\IFX_Zephyr\devcon2027\devcon-training\labs\e84-dashboard-cheat` |
   | Advanced options | Leave collapsed. All defaults are correct for this lab. |

   **Choose the board by its grey identifier ending in `/m55`.** Workbench may show `PSOC Edge84 Evaluation Kit (M33_S)` for multiple entries, even for the `/m55` target.

3. Select **Create**.
4. Right-click the new **e84-dashboard-cheat** application, then select **Configure → Sysbuild → Enable**.

A short notification confirms that sysbuild is enabled. The menu continues to show both **Enable** and **Disable**; that's normal.

**Why sysbuild?** PSOC™ Edge has two processor cores. Sysbuild builds both the dashboard for the Arm® Cortex®-M55 core and a small companion image for the Cortex®-M33 core that starts the M55 core. You need both.

## Step 9. Build the dashboard

Select **Build** on the **e84-dashboard-cheat** application, using the gear icon.

The first build takes several minutes. **Expected:** the build finishes without errors, and the output includes memory summaries for **two** images: the dashboard and `enable_cm55`. You don't need to flash the kit for pre-work.

Some warnings are normal and don't block the build, including:

- `unit address and first address in 'reg' (0x…) don't match`
- `-Wdouble-promotion`
- `ccache` not found
- `Rebasing domain build directories`

If the build **fails**, scroll up to the **first** line containing `error`, and send us that line plus about 20 lines above it.

## Ready-to-attend checklist

- [ ] The training workspace uses the profile you created in Step 1. Workbench for Zephyr is installed there, its host tools pass verification, and there are no ModusToolbox™ extensions in that profile.
- [ ] The workspace is in the folder you chose, and Step 4 confirmed its terminal uses Python from the workspace's `.venv`.
- [ ] `west devcon-setup` selected Programming Tools 1.9 or newer and reported `=== Setup complete`.
- [ ] Zephyr SDK 1.0.1 (arm) appears in **Toolchains**.
- [ ] The dashboard built successfully, with **two** images.


## Getting help

| Problem | What to do |
|---|---|
| The new profile isn't active | In the Command Palette (Ctrl+Shift+P), run **Profiles: Switch Profile** and select the profile you created in Step 1. |
| The new profile shows installed extensions or custom settings | Confirm you chose **Copy from: None**. Items applied to all profiles can still appear. Send us their names (not settings values); don't uninstall anything or change shared settings. |
| Downloads fail with a certificate or SSL error | Your company network inspects encrypted traffic. Ask IT for the approved proxy or certificate setup. **Don't** turn off certificate checking. |
| Workbench reports *Fail to execute west init command* because *cmake.enableAutomaticKitScan is not a registered configuration* | Dismiss this specific error and verify the workspace in Step 4. Don't install CMake Tools or re-import just to clear this message. |
| Workbench shows *access denied* during import | Send us the full message. Don't try another import method. |
| Python location in Step 4 is wrong | Follow the fix in Step 4. Don't install packages into a different Python. |
| `west` is not recognized | Open a terminal from the **devcon2027** workspace in the Workbench sidebar and repeat Step 4. |
| `west devcon-setup` reports *unknown command* or *can't load west manifest* | The workspace import didn't finish or used an old copy of the training files. Send us the message; don't import again until we reply. |
| `west devcon-setup` says *Programming Tools 1.9 or newer was not found* | Complete Step 5, then run `west devcon-setup` again. |
| You already built the dashboard before updating Programming Tools | Run `west devcon-setup` again, then do a fresh (pristine) build with sysbuild still enabled so the build picks up the new programmer. |
| `west devcon-setup` stops with another error | Send us the messages above the error. Running it again is safe. |
| PowerShell says scripts are disabled, or that it's in *ConstrainedLanguage* mode | Your laptop policy blocks a required step. Contact us and your IT team; don't change security settings yourself. |
| Build fails | Send the first error line and about 20 lines above it. |

When you contact us, include:

- The **step number**, plus the command you ran or the button you selected.
- The **error text**, copied rather than retyped, or a screenshot.
- For a terminal, setup, or build problem, include the output of the Step 4 check.

