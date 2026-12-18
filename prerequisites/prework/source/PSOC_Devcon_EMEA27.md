# PSOC™ DEVCON EMEA 2027 hands-on course requirements

## Instructions

1. Check tables of [ModusToolbox™ requirements](#_Install_or_Update_1) and [additional tools](#_Additional_tools), and install ALL the tools for the courses and tracks you are attending to before the event

2. Complete [pre-requisite courses](#_Pre-requisite_courses_to) before the event

3. Run `run-prerequisite-check.cmd` to check your tools, then review the report for the tracks you plan to attend. See [Check your prerequisites](#check-your-prerequisites).

## Contacts

For questions or issues, contact:

* PSOC™ Edge:

    * Luis Reynoso, [Luis.Reynoso@infineon.com](mailto:Luis.Reynoso@infineon.com)

* PSOC™ Control:

    * Jahangir Mansoori, [Jahangir.Mansoori@infineon.com](mailto:Jahangir.Mansoori@infineon.com)

* PSOC™ Multi-Sense:

    * Kyle Reynolds, [Kyle.Reynolds@infineon.com](mailto:Kyle.Reynolds@infineon.com)

* Zephyr and MTB Advanced:

    * Clark Jarvis, [Clark.Jarvis@infineon.com](mailto:Clark.Jarvis@infineon.com)

## <span id="_Install_or_Update_1"></span>Install or Update ModusToolbox and MTB tools

Use this table to check ModusToolbox requirements for the DevCon tracks which you are participating in.

✓ indicates a required tool; an empty cell indicates no requirement in the source matrix.

| Tool | Version (or later) | PSOC™ Control | PSOC™ Edge | PSOC™ Multi-Sense | Gold training | Zephyr | ModusToolbox advanced |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| ModusToolbox Tools Package | 3.9 | ✓ | ✓ | ✓ | ✓ | | ✓ |
| Eclipse IDE for ModusToolbox | 2026.3.0 | ✓ | | | ✓ | | |
| ModusToolbox Programming Tools | 1.9.0 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Arm GNU Toolchain (GCC) | 14.2.1 | ✓ | ✓ | ✓ | ✓ | | ✓ |
| ModusToolbox Edge Protect Security Suite | 2.2.0 | | ✓ | | ✓ | | ✓ |
| DEEPCRAFT Audio Enhancement Tech Pack | 1.3.0 | | ✓ | | ✓ | | |
| ModusToolbox Audio SW Codecs Tech Pack | 1.0.3 | | ✓ | | ✓ | | |
| ModusToolbox CAPSENSE and Multi-Sense | 1.6 | | | ✓ | ✓ | | |
| ModusToolbox Motor Suite GUI | 2.12 | ✓ | | | ✓ | | |
| ModusToolbox Power Suite | 1.2.0 | ✓ | | | ✓ | | |
| ModusToolbox LiveMonitoring | 1.0.x | ✓ | | | ✓ | | |
| ModusToolbox Machine Learning Pack | 3.3.0 | | ✓ | | ✓ | | |
| DEEPCRAFT Studio | 5.14.5788 | | ✓ | | ✓ | | |
| DEEPCRAFT ModelConverter | 5.11.5765 | | ✓ | | ✓ | | |

### Install or Update ModusToolbox v3.9.0

If the ModusToolbox Software is not installed, please download the software from the [Infineon website](https://www.infineon.com/design-resources/development-tools/sdk/modustoolbox-software) and follow the [Installation Guide](https://www.infineon.com/row/public/documents/30/68/infineon-modustoolbox-software-installation-guide-gettingstarted-en.pdf).

If ModusToolbox is already installed, confirm the version is v3.9 or higher:

* Open ModusToolbox Setup:

<div class="figure-images">
<img src="assets/images/image_002.png" alt="Open ModusToolbox Setup" style="width:749px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

* Verify the installed version is v3.9.0 or higher:

<div class="figure-images">
<img src="assets/images/image_003.png" alt="ModusToolbox version" style="width:1149px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

### Install or Update ModusToolbox Packages as required for your courses

Using the table at the front of this document, install or update **all** of the ModusToolbox packages for your courses.

<div class="figure-images">
<img src="assets/images/image_004.png" alt="ModusToolbox Packages for PSOC™ Edge training labs" style="width:1149px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

**Tools can also be installed from direct links:**

* ModusToolbox: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolbox>
* Eclipse IDE: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.mtbeclipse>
* Programming tools: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.modustoolboxprogtools>
* Arm GNU Toolchain: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.mtbgccpackage>
* Edge Protect Security Suite: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.modustoolboxedgeprotectsecuritysuite>
* DEEPCRAFT audio enhancement tech pack: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.deepcraftaudioenhancementtechpack>
* Audio SW codecs tech pack: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxpackaudioswcodecs>
* CAPSENSE and Multi-Sense pack: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.modustoolboxpackmultisense>
* Motor Suite: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.ifxmotorsolutions>
* Power Suite: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxpowersuite>
* Live Monitor: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxpacklivemonitor>
* Machine learning pack: <https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxpackmachinelearning>
* DEEPCRAFT Studio: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.deepcraftstudio>
* DEEPCRAFT Model Converter: <https://softwaretools.infineon.com/assets/com.ifx.tb.tool.deepcraftmodelconverter>

## <span id="_Additional_tools"></span>Additional tools

| Tool | Version (or later) | PSOC™ Control | PSOC™ Edge | PSOC™ Multi-Sense | Gold training | Zephyr | ModusToolbox advanced |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Microsoft Visual Studio Code | 1.139 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Infineon ModusToolbox AI Assistant (VS Code extension) | - | ✓ | ✓ | | ✓ | | |
| Tera Term, or other serial terminal | - | ✓ | ✓ | ✓ | ✓ | | ✓ |
| Git for Windows | 2.55 | | | | | | ✓ |
| Workbench for Zephyr (VS Code extension) and Zephyr workspace | - | | | | | ✓ | |
| J-Link Driver | v9.74 | ✓ | | | ✓ | | |
| LLVM ARM Compiler | 19.1.5 | | ✓ | | ✓ | | |
| Audacity | v3.7.5 | | ✓ | | | | |
| EEZ-Studio | v0.29.0 | | ✓ | | ✓ | | |
| Python 3 with pypng and lz4 modules | v3.12 | | ✓ | | ✓ | | |
| pngquant | v2.17.0 | | ✓ | | ✓ | | |
| DEEPCRAFT Voice Assistant account | - | | ✓ | | ✓ | | |
| Nmap | v7.98 | | ✓ | | | | |
| Wireshark | v4.6.3 | | ✓ | | | | |
| GitHub Copilot or other AI assistant | - | Recommended | Recommended | Recommended | Recommended | Recommended | Recommended |
| MATLAB Simulink (Infineon FAE/SAE only) | R2025b | Recommended | | | | | |

### Tools shared across multiple tracks

#### Install Microsoft Visual Studio Code

[Microsoft Visual Studio Code](https://code.visualstudio.com/download?_exp_download=fb315fc982) is a modern IDE that allows for extensions such as the [**ModusToolbox for VS Code**](https://marketplace.visualstudio.com/items?itemName=InfineonAG.modustoolbox-for-vscode) to be used to build, program, and debug embedded firmware projects for PSOC™ devices.

Once installed, launch Microsoft VS Code from the Windows search bar.

<div class="figure-images">
<img src="assets/images/image_006.png" alt="Visual Studio Code in Windows search bar" style="width:368px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

Once you open VS Code, click on the **Extensions** icon, then search for “Infineon”. Click on **Infineon ModusToolbox™ for VS Code**, then in the main view click the install button.

<div class="figure-images">
<img src="assets/images/image_007.png" alt="Installing ModusToolbox™ for VS Code extension" style="width:1200px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

Once installed, press **ctrl+shift+p** to open the command palette. Then type **Infineon ModusToolbox™ for VS Code: Show Main Page**. Click on the command to execute it and the extensions main page will open. An icon in the top right will be available to take you back to the extension as long as the extension is running.

<div class="figure-images">
<img src="assets/images/image_008.png" alt="ModusToolbox™ for VS Code extension main page" style="width:1200px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install Infineon ModusToolbox AI Assistant for VS Code

The [**Infineon ModusToolbox™ AI Assistant**](https://marketplace.visualstudio.com/items?itemName=InfineonAG.modustoolbox-ai) extension is required for the PSOC™ Control, PSOC™ Edge, and Gold tracks. It requires Visual Studio Code and the Infineon ModusToolbox™ for VS Code extension.

1. In VS Code, click the **Extensions** icon and search for "ModusToolbox AI".
2. Click **Infineon ModusToolbox™ AI Assistant**, then click **Install**. VS Code also installs the Infineon ModusToolbox™ for VS Code extension if it is not already installed.

#### Install a serial terminal emulator (e.g. Tera Term)

A serial terminal will be used for some labs. [Tera Term](https://teratermproject.github.io/index-en.html) is just one recommendation. Visual Studio Code also has an extension for a [serial monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor).

#### Install Git for Windows

1. Download and install Git for Windows from <https://git-scm.com/install/windows>

2. When installing, make sure Git is added to the PATH

<div class="figure-images">
<img src="assets/images/image_009.png" alt="Add Git to PATH" style="width:639px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. Confirm installation by opening a command prompt and typing `git --version`.

### Additional tools for PSOC™ Control

#### J-Link Driver installation

J-Link drivers are needed to program and debug some kits, today the following kits are supported by J-Link:

* KIT\_PSC3Mx\_CCy, with x = [5, 6, 8] and with y = [1 or 2]
* KIT\_PSC3M6\_EVK

1. Go to <https://www.segger.com/downloads/jlink/>

2. Select the latest J-Link driver version

3. Pick the installer according to your operating system

<div class="figure-images">
<img src="assets/images/image_011.png" alt="Download J-Link drivers" style="width:1200px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

4. Wait until the installation is complete.

5. When accepting the default installation flow provided by SEGGER, the J-link software will be added to the folder retaining the version number: **JLink\_V974**.

6. Open the environment variable window and add or edit the user variable to point to this J-Link folder:

**Variable name**: MTB\_JLINK\_DIR

**Variable value**: C:\Program Files\SEGGER\JLink\_V974 (or follow the number of the version installed)

<div class="figure-images">
<img src="assets/images/image_012.png" alt="Add environment variable for J-Link" style="width:658px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install MATLAB Simulink R2025b (Infineon FAE/SAE only)

MATLAB Simulink R2025b is not required, but it is recommended for internal Infineon FAEs and SAEs attending the PSOC™ Control track.

1. Request MATLAB R2025b with Simulink and Embedded Coder from the Infineon IT Shop.
2. Install the Embedded Coder support package for PSOC™ Control by following the instructions on [GitHub](https://github.com/Infineon/embedded-coder-support-for-psoc-control/blob/master/README.md).

### Additional tools for PSOC™ Edge

#### Install LLVM ARM Compiler

The Arm® LLVM compiler is a free open-source compiler used for some PSOC Edge labs, such as voice and audio.

1. Download the Arm® LLVM Compiler Embedded Toolchain v19.1.5 from the Arm® GitHub site: <https://github.com/ARM-software/LLVM-embedded-toolchain-for-Arm/releases/>

<div class="figure-images">
<img src="assets/images/image_013.png" alt="Download and install ARM LLVM Compiler" style="width:1200px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. Extract the downloaded zip file into the user folder, for example `C:\Users\<user>\LLVM-ET-Arm-19.1.5-Windows-x86_64`.

3. When using LLVM in Visual Studio Code, open the ModusToolbox extension, select the LLVM toolchain and configure the path accordingly

<div class="figure-images">
<img src="assets/images/image_014.png" alt="Configure LLVM Compiler in VS Code" style="width:1157px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install Audacity v3.7.5 or later

Audacity is a free and open source, cross-platform software for recording and editing sounds. For the audio labs it will be used for audio capture, visualizations, and analysis.

1. Download and install Audacity for your OS:
   <https://www.audacityteam.org/download/>

> **Note:** When Audacity starts for the first time, you may be asked to configure or link a cloud service at audio.com. You do not need this feature.

#### Install EEZ-Studio v0.29.0 or later

EEZ-Studio is required to create a custom UI for PSOC Edge graphics.

1. Visit <https://www.envox.eu/studio/studio-introduction/> and download EEZ-Studio

2. After installing, confirm tool can run

<div class="figure-images">
<img src="assets/images/image_015.png" alt="EEZ-Studio" style="width:1188px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install Python 3 with pypng and lz4 modules

> **Note:** The spreadsheet specifies Python 3.12 or later; the Word document's heading says v0.24.0. Confirm the required version with the course team.

Python 3 and modules are only required for graphics labs using EEZ-Studio.

1. Visit <https://www.python.org/downloads/> and install Python3

   Make sure Python is added to environment variables during installation.

<div class="figure-images">
<img src="assets/images/image_016.png" alt="Adding Python to environment variables during installation" style="width:656px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. After installing, open a command prompt to confirm the Python version and installation path by running:

   ```text
   python --version
   where python
   ```

> **Note:** If Python is not found in PATH, reinstall or [troubleshoot](https://docs.python.org/3/using/windows.html).

3. Install “pypng” and “lz4” Python modules. Run the following commands in a command prompt.

   ```text
   python -m pip install pypng==0.20220715.0
   python -m pip install lz4
   ```

4. Confirm the “pypng” and “lz4” modules are installed with `pip list`.

#### Install pngquant v2.17.0 or later

Pngquant is only required for graphics labs using EEZ-Studio.

1. Visit <https://pngquant.org/>, download and install pngquant

2. After installing, add the pngquant path to the system or user PATH

<div class="figure-images">
<img src="assets/images/image_017.png" alt="Adding pngquant to environment variables" style="width:1048px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. To confirm installation, open a command prompt and run `pngquant --version`.

#### Create DEEPCRAFT™ Voice Assistant account

1. Visit <https://deepcraft-voice-assistant.infineon.com/welcome>

2. Click Login and confirm you can login to the cloud tool, or create an account if necessary.

<div class="figure-images">
<img src="assets/images/image_018.png" alt="Create DEEPCRAFT Voice Assistant account" style="width:1200px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install Nmap v7.98

Nmap is a free, open-source command-line tool used for network discovery and security auditing. We will be using Nmap for some PSOC Edge Wireless labs.

1. Download and install Nmap v7.98 (or newer) from <https://nmap.org/download> (admin rights needed).

2. When installing select “Register Nmap path” to add Nmap to the system path (default setting).

<div class="figure-images">
<img src="assets/images/image_019.png" alt="Register Nmap path" style="width:499px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. Confirm installation by opening a command prompt and typing `nmap --version`.

#### Install Wireshark v4.6.3

Wireshark is a free computer program that captures and inspects data moving across a network. We will be using Wireshark for some PSOC Edge Wireless labs.

1. Download and install Wireshark v4.6.3 (or newer) from <https://www.wireshark.org/download.html> (admin rights needed).

2. Default installation settings are OK.

3. Confirm installation by opening Wireshark from your OS

<div class="figure-images">
<img src="assets/images/image_020.png" alt="Running Wireshark" style="width:962px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install GitHub Copilot extension (or other AI assistant)

GitHub Copilot or another AI assistant is not required for DevCon sessions, but it is highly recommended for some advanced customizations. Presenters will highlight potential advantages and tips-and-tricks using AI tools.

#### Install GitHub Copilot extension for Infineon employees

1. Instructions to install GitHub Copilot are available at <http://goto/copilot>

    1. Read instructions at Getting Started: <https://confluencewikiprod.intra.infineon.com/spaces/DEVSTACK/pages/1798207560/2.+Copilot+-+Getting+Started>

    2. Request GitHub Copilot license: <https://confluencewikiprod.intra.infineon.com/spaces/DEVSTACK/pages/2219312433/2.1+Copilot+-+Get+Access+to+Github+Copilot>

    3. Set up Copilot for VSCode: <https://confluencewikiprod.intra.infineon.com/spaces/DEVSTACK/pages/2221394955/2.2.1+Copilot+-+VS+Code>

2. Confirm installation by opening a Copilot chat in VS Code (Ctrl + Shift + i)

<div class="figure-images">
<img src="assets/images/image_021.png" alt="Copilot chat in VS Code" style="width:1045px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Install AI assistant for non-Infineon employees

1. Follow your organization’s guidelines for installing AI assistant tools or request a personal license.

### Additional tools for Zephyr

#### <span id="_Install_Zephyr_dependencies"></span>Set up Workbench for Zephyr and the training workspace

Follow the [PSOC™ Edge Zephyr Training: Pre-work Setup Guide](https://github.com/luisreynosoIFX/psoc-training-devcon-emea-2027/blob/main/zephyr/PSOC_Edge_Zephyr_Prework.md) ([PDF](https://github.com/luisreynosoIFX/psoc-training-devcon-emea-2027/raw/refs/heads/main/zephyr/PSOC_Edge_Zephyr_Prework.pdf)). It installs Workbench for Zephyr in a separate VS Code profile, downloads the training workspace, and builds the PSOC™ Edge lab application. Allow 1–2 hours, mostly for downloads.

> **Note:** Workbench for Zephyr installs its own build tools (CMake, Ninja, Python, and others). You don't need to install them separately or add them to PATH. The guide also requires ModusToolbox™ Programming Tools 1.9 or newer.

## Check your prerequisites

The prerequisite checker runs on Windows. It checks installed software and selected commands and creates an HTML report grouped by track. Run it after installing the tools, and again after making changes.

### Download and run the checker

1. Download the [latest prerequisite checker bundle](assets/downloads/prerequisites_check_latest.zip).
2. Extract the ZIP file to a folder on your Windows computer. Keep `run-prerequisite-check.cmd` and `check-prerequisites.ps1` together in the extracted folder.
3. Double-click `run-prerequisite-check.cmd`. Wait for the check to finish; the command window may close when it succeeds. If the check reports an error, read the message in the command window.
4. Open `PSOC_DevCon_prerequisites_report.html` from the same folder in a web browser. The report is not opened automatically.

<img src="assets/images/checker-folder-illustration.svg" alt="Illustration of the extracted checker folder and generated report" style="width:1000px; max-width:100%; height:auto; display:block; margin:0 auto;" />


### Review the report

Find each track you plan to attend and review its summary and tool rows. The report shows the required and detected versions and detection details. The illustration below shows example statuses, not results from an actual computer.

* **Pass**: The automated check found the tool and, when applicable, its version meets the checker's minimum.
* **Missing**: The checker did not find the tool. Install it or check the detection details.
* **Outdated**: The detected version is below the checker's minimum. Update the tool.
* **Review**: Check the details and confirm the requirement manually. For example, the DEEPCRAFT Voice Assistant account requires manual confirmation.
* **Optional**: The item was not found but is optional and does not affect the track summary. For example, MATLAB R2025b is optional for the PSOC™ Control track.
* **Recommended**: GitHub Copilot Chat was not found in VS Code. An AI assistant is highly recommended for advanced customizations but is not required; another AI assistant may be used. This status does not affect the track summary.

<img src="assets/images/checker-report-illustration.svg" alt="Illustration of prerequisite report status rows" style="width:1100px; max-width:100%; height:auto; display:block; margin:0 auto;" />


The checker uses Windows installed-program entries and commands available on PATH; some packages or accounts need manual confirmation. A tool can be installed but not detected, so inspect the details and verify it manually if needed. The checker may not cover every prerequisite or reflect every version in the tables. Use the tables and course instructions as well as the report.

#### Check Edge Protect Tools on PATH

The report checks the installed Edge Protect Security Suite and the `edgeprotecttools` command separately. The command-line check runs `edgeprotecttools version` and shows which executable the command prompt resolves first. If several copies are found, the report lists them and asks you to review PATH order, even if the first version meets the minimum. An older copy in a Python `Scripts` folder can take priority over the newer suite executable.

To investigate, open a new Windows command prompt and run:

```text
where edgeprotecttools
edgeprotecttools version
```

The first path is the command that runs in that command prompt. If it is outdated or is not the intended copy, update or reorder PATH so that the desired Edge Protect Tools `tools\edgeprotecttools\bin` directory takes precedence, or update the Python-installed copy as appropriate. Reopen the command prompt and rerun the checker. A command in the current directory can also take precedence over PATH entries.

## <span id="_Pre-requisite_courses_to"></span>Pre-requisite courses to attend the DEVCON training

### PSOC™ Control

#### E3 Power Suite

* E2 Training attendance on PSC3M/P5 given previous years (2024 or 2025)
* alternatively do self-learning leveraging the training available on Infineon Academy at the following link:

<https://catalog.ap-sg-1.icp.infineon.com/pal-catalog?language=1&query=PSOC%E2%84%A2+Control+C3+Session>

#### PSC3M6 Delta

* E2 Training attendance on PSC3M/P5 given previous years (2024 or 2025)
* alternatively do self-learning leveraging the training available on Infineon Academy at the following link:

<https://catalog.ap-sg-1.icp.infineon.com/pal-catalog?language=1&query=PSOC%E2%84%A2+Control+C3+Session>

Training material is also available on [GitHub](https://github.com/Infineon/psoc-training-control-c3-entry-main).

#### PSOC Control C3 Motor Training

* E2 Training attendance on PSC3M/P5 given previous years (2024 or 2025)
* alternatively do self-learning leveraging the training available on Infineon Academy at the following link:

<https://catalog.ap-sg-1.icp.infineon.com/pal-catalog?language=1&query=PSOC%E2%84%A2+Control+C3+Session>

Training material is also available on [GitHub](https://github.com/Infineon/psoc-training-control-c3-entry-main).

* Also, it is not mandatory but for colleagues who attended motor training last time can do a refresher : self-learning leveraging the training available on Infineon Academy at the following link:

<https://infineon-academy.csod.com/ui/lms-learning-details/app/material/43b370a4-bcfb-4d49-acb9-b24ba7b3f140>

### PSOC™ Edge

#### Introduction to PSOC™ Edge

* Complete self-learning session.

    * Available at [github](https://github.com/Infineon/mtb-training-psoc-edge-e84-introduction), with video at [Infineon Academy](https://infineon-academy.csod.com/samldefault.aspx?ouid=1&returnURL=%252fDeepLink%252fProcessRedirect.aspx%253fmodule%253dlodetails%2526lo%253dE11A8A78-7FA0-44FE-8C2B-DDE1EF4F6E79).

#### Getting started with the development ecosystem for PSOC™ Edge E84

* Complete Lab #1 (hello world) using VSCode.

    * Self-learning session (using Eclipse) available at [github](https://github.com/Infineon/mtb-training-psoc-edge-e84-intro-ecosystem), with video at [Infineon Academy](https://infineon-academy.csod.com/samldefault.aspx?ouid=1&returnURL=%252fDeepLink%252fProcessRedirect.aspx%253fmodule%253dlodetails%2526lo%253dC7F4F0FC-A976-4C1A-9A19-4C6C41C6238B).
    * Updated lab manual using VSCode available at <https://luisreynosoifx.github.io/psoc-training-devcon-emea-2027/edge-intro-ecosystem/PSE84_Introductory_Ecosystem_E2_Training_manual.html>
