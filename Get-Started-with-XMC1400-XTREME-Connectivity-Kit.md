# Get Started with XMC1400 XTREME Connectivity Kit

<a name="top"></a>

[tocstart]: # (toc start)

* [Project Structure](#project-structure)
* [System Overview](#system-overview)
  * [Hardware Setup](#hardware-setup)
    * [Overall Setup](#overall-setup)
    * [XMC1400 XTREME Connectivity Kit](#xmc1400-xtreme-connectivity-kit)
    * [OPTIGA™ Trust M esWiFi Feather Wing™](#optiga-trust-m-eswifi-feather-wing)
    * [OPTIGA™ Trust M Feather Wing™](#optiga-trust-m-feather-wing)
* [Using OPTIGA™ Trust M](#using-optiga-trust-m)
  * [Quickstart](#quickstart)
    * [Flash the binary](#flash-the-binary)
    * [Logger setup](#logger-setup)
    * [Available commands](#available-commands)
* [Advanced Setup](#advanced-setup)
  * [Setting up DAVE™ IDE on PC](#setting-up-dave-ide-on-pc)
  * [Debug OPTIGA™ Trust M Example Application Project with DAVE™](#debug-optiga-trust-m-example-application-project-with-dave)
  * [Logger Control](#logger-control)
  * [Shielded Connection Control](#shielded-connection-control)
* [Troubleshooting](#troubleshooting)

[tocend]: # (toc end)

## Project structure
The project consists of the DAVE™ specific files and folders, and an integrated git submodule from the OPTIGA™ Trust M hostcode [repository](https://github.com/Infineon/optiga-trust-m). This is a ready to work DAVE™ project prepared to demonstrate features of the OPTIGA™ Trust M security chip.
If you are looking for a Keil based project you can download and check out this [archive](https://github.com/Infineon/optiga-trust-m/releases/download/v1.30.885/OPTIGA_Trust_M_V1_1.30.885.zip)

[Top](#top)

## System Setup

This section explains the basic components required for the system setup.

### System Overview

![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/xtreme-connectivity-kit-3.png)

This system consists of the following components:
1. XMC1400 XTREME Connectivity Kit 
    * The XMC1400 XTREME Connectivity Kit is an evaluation board with XMC1404 Microcontroller from Infineon. 
    * It can connect to a WiFi access point or to a BLE device, using the OPTIGA™ Trust M esWiFi Feather Wing™.It is compatible with Adafruit Feather Wing™ alike boards.
    * It is used as a reference platform for IoT End-to-End Security and Connectivity.
    * It interacts with OPTIGA™ Trust M secure element via I2C.
2. OPTIGA™ Trust M esWiFi Feather Wing™
    * OPTIGA™ Trust M esWiFi Feather Wing™ contains the OPTIGA™ Trust M chip. It is compatible with Adafruit Feather Wing™ alike boards. It can act as a stand alone module or driven by a host controller.

NOTE: For more information referent to the [Extended User Guide](https://github.com/oscarcreativeshop/optiga-trust-m-1/blob/master/documents/XMC1400_XTREME_Connectivity_Kit_Users_Guide_v1.10.pdf)  

The following interface/connection is done among the above components:
    * Micro USB data cable (with Data line) from PC is connected to XMC to supply power.

[Top](#top)

### Hardware Setup

#### Overall Setup

![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/xtreme-connectivity-kit-5.png)

#### XMC1400 XTREME Connectivity Kit

![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/xmc1400-xtreme-features-io.png)

[Top](#top)

#### OPTIGA™ Trust M esWiFi Feather Wing™

The OPTIGA™ Trust M esWiFi Feather Wing™ is a Wi-Fi/BLE shield. It comes with the Inventek ISM4343-WBM-L54 wireless module (Based on Cypress CYW4343). It is equipped with the OPTIGA™ Trust M security chip. The OPTIGA™ Trust M esWiFi Feather Wing™ has two modes of operation: Stand Alone or driven by a Host Controller. For more information referent to the [Extended User Guide](https://github.com/oscarcreativeshop/optiga-trust-m-1/blob/master/documents/XMC1400_XTREME_Connectivity_Kit_Users_Guide_v1.10.pdf)

![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/optiga-eswifi-features-io.png)

#### OPTIGA™ Trust M Feather Wing™

The OPTIGA™ Feather Wing™ board provide a standardized form factor that is compatible with Adafruit's Feather Wing™ alike boards,  allowing a ‘plug and play’ approach for easy prototyping.

![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/optiga-feather-features-io.png)

The OPTIGA™ Feather Wing™ is equipped with OPTIGA™ Trust M security chip.

_Note: Ensure no voltage supplied to any of the pins exceeds the XMC1400 XTREME Connectivity Kit absolute maximum rating of 3.3 V._

[Top](#top)

### Software Setup
 
* DAVE 4.4.2 and device feature 2.2.4, which can be downloaded from Infineon website. 
    * Link to download DAVE 4.4.2: [Dave Download](https://infineoncommunity.com/dave-download_ID645)
    * Note: The path where DAVE tool is extracted is henceforth referred to as <DAVE_PATH>.
* Segger J-Link tool v6.00 or greater for flashing software on XMC. 
    * Link to download Segger: J-Link tool [Download for Windows, Linux, Mac](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
    * Link to download manual: J-Link manual [Download](https://www.segger.com/downloads/jlink/)
* Download and install [Tera Term](https://osdn.net/projects/ttssh2/releases/) (recommended)
* This repository either via a direct [Download](https://github.com/Infineon/getstarted-optiga-trust-m/releases) or a git clone 
* (optional) Build-in debugger on the board is sufficent enough for msot of use cases, however if you require more features we do recommend to use the [Segger Ozone J-Link debugger](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) (the trial version is available)

[Top](#top)
## Using the XMC1400 XTREME OPTIGA™ Trust M Connectivity Kit

### Quickstart

#### Flash the binary

1. Power up the kit by connecting Micro USB cable between PC and Debugger micro USB.
1. Run JFlashLite.exe from JLink installation folder. It shows a notice window. Click OK.
1. Click on **Device** to select a target device
    1. Select Infineon as Manufacturer and Device as XMC1404-200, and then click OK
1. Select hex file (`bin/xmc1400-getstarted-optiga-trust-m.hex`) to be flashed under **Data File** and click on **Program Device**. It then shows the programming progress window.
1. Flash download completed

#### Logger setup

1. Connect the OPTIGA™ Trust M esWiFi Feather Wing™ or the OPTIGA™ Trust M Feather Wing to XMC1400 XTREME board using header P6.
1. Connect the XMC1400 XTREME board to the computer using a micro-usb cable.
1. Verify the COM port assigned to the XMC1400 XTREME board.
1. Open a Terminal window.
1. Configure COM port with 115200 8N1
1. Once connected, the terminal displays the text “Press any key to start example demonstration”.
1. The logs of the example execution are displayed along with status of each example as Passed or Failed
<details> <summary> Sample output with `optiga --selftest` command  </summary> 
  <img src="https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_m_tera_term.jpg">
</details>

#### Available commands

* `optiga --selftest`     - run all tests at once with performance output
* `optiga --init`         - initialize optiga
* `optiga --deinit`       - de-initialize optiga
* `optiga --readdata`     - read data
* `optiga --writedata`    - write data
* `optiga --bind`         - binding host with optiga
* `optiga --hibernate`    - hibernate and restore
* `optiga --counter`      - update counter
* `optiga --protected`    - protected update
* `optiga --hash`         - hashing of data
* `optiga --prf`          - tls pfr sha256
* `optiga --random`       - random number generation
* `optiga --ecckeygen`    - ecc key pair generation
* `optiga --ecdsasign`    - ecdsa sign
* `optiga --ecdsaverify`  - ecdsa sign and verify signature
* `optiga --ecdh`         - ecc diffie hellman
* `optiga --rsakeygen`    - rsa key pair generation
* `optiga --rsaasign`     - rsa sign
* `optiga --rsaverify`    - rsa sign and verify signature
* `optiga --rsaencmsg`    - rsa encrypt message
* `optiga --rsaencsession`- rsa encrypt session
* `optiga --rsadecstore`  - rsa decrypt and store data on chip
* `optiga --rsaencexp`    - rsa decrypt and export data

[Top](#top)
## Advanced Setup
 
This section explains the steps to build and debug OPTIGA™ Trust M example application.

[Top](#top)
### Setting up DAVE™ IDE on PC 

1. Refer to the installation guide in <DAVE_PATH> to install DAVE™ on your PC.
2. Start DAVE™ from `<DAVE_PATH>\eclipse\DAVE.exe`.
3. Eclipse Launcher will pop-up. Select the workspace for DAVE™.

[Top](#top)
### Debug OPTIGA™ Trust M Example Application Project with DAVE™

1. Make the connections among XMC1400 XTREME Connectivity Kit, OPTIGA™ Trust M Feather Wing.
2. Power up the kit by connecting Micro USB cable between PC and Debugger micro USB port (**X100** Port on the board)
3. Set your working directory in the just cloned project ** getstarted-optiga-trust-m **
4. Import example application project into DAVE IDE, by navigating through **File** -> **Import**. In Import pop-up, select Existing Projects into Workspace under General and then click Next.
5. In options, choose "Select Root Directory" option.
6. Browse to `<INSTALLDIR>\getstarted-optiga-trust-m` for Select root directory, select xmc1400-getstarted-optiga-trust-m and then click Finish. 
7. Set example project as an active project by right-click on project and select **Set Active Project**
8. Select the build configuration by right-click on example project and then select **Build Configurations** -> **Set Active** -> **Debug**.
9. Within project go to: optiga-trust-m-1/externals/mbedtls/include/mbedtls
10. Open config.h, and search for "MBEDTLS_AES_FEWER_TABLES". Uncomment #define MBEDTLS_AES_FEWER_TABLES and save.
11. Build the project in debug configuration. It should be error free.
12. Before launching the debugger, ensure that values are properly updated for variables like jlink_gdbserver and jlink_path. Navigate through **Window **-> **Preferences **-> **Run/Debug** -> **String Substitution** and update values if there is a need.
13. Launch debugger for debug of example application by clicking on bug symbol.
![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/optiga_trust_m_howto_debug.png)
14. Create a debug configuration and then click on Debug.
![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/XTREME1400_DAVE_Debug_1.png)
15. If Window prompts to confirm the perspective switch, check the Remember my decision, and click yes.
16. Start the debugger.
![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/XTREME1400_DAVE_Debug_2.png)
15. Refer to the [Logger Setup section](#logger-setup) to setup the USB, but skip the "Reset the board" step

[Top](#top)
### Logger Control

By default only logging from example is enabled in the release package.
Further control for OPTIGA™ Trust M host code logging is available in [`optiga_lib_config.h.`](https://github.com/Infineon/optiga-trust-m/blob/master/optiga/include/optiga/optiga_lib_config.h#L108).
The macro OPTIGA_LIB_ENABLE_LOGGING provides complete control to enable/disable logging at host code. In addition, logging at UTIL, CRYPT, CMD and COMMS layer can be controlled using the following macros,
*  OPTIGA_LIB_ENABLE_UTIL_LOGGING
*  OPTIGA_LIB_ENABLE_CRYPT_LOGGING
*  OPTIGA_LIB_ENABLE_CMD_LOGGING
*  OPTIGA_LIB_ENABLE_COMMS_LOGGING
For Example,
1. To enable logging for only COMMS layer, enable OPTIGA_LIB_ENABLE_COMMS_LOGGING and disable rest all layer macros.
2. Build the project and run the project
![](https://github.com/oscarcreativeshop/Assets/blob/master/Pictures/optiga_trust_m_getstarted_logger.png)

[Top](#top)
### Shielded Connection Control
To execute the example without shielded connection, disable the macro OPTIGA_COMMS_SHIELDED_CONNECTION in file [`optiga_lib_config.h.`](https://github.com/Infineon/optiga-trust-m/blob/master/optiga/include/optiga/optiga_lib_config.h#L108)


[Top](#top)
## Troubleshooting

| No | Problem | Possible reason | Solution |
| ------------- |-----| ----------- | ---- |
| 1     | The RED LED light is “Not on” on XMC1400 XTREME Connectivity kit  | No power supply | Verify that power supply is connected to XMC1400 IoT Connectivity kit. |
| 2     | CDC port not detected  | SW not correctly installed | In device manager, click on the malfunctioning CDC port and select to manually install the driver. Provide directory as C:\ for path to install the driver. |
| 3     | Problem occurred during debugger launch   | Debug session is not terminated | Go to Debug perspective and remove all terminated launches. |

[Top](#top)