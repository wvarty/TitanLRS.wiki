# Web-Based LUA Configuration for TitanLRS

This document describes how to set up and use the Web-Based LUA configuration feature available in the Titan Dynamics forks of ExpressLRS.

## Background

ExpressLRS (ELRS) transmitter modules are traditionally configured via Lua scripts running on EdgeTX-compatible handsets. While effective, this approach creates a dependency on specific handset hardware and introduces friction in field workflows - particularly for operators who need to adjust settings across multiple modules and who may not have immediate access to a compatible handset.

The **Web-Based LUA** feature solves this problem by hosting a full configuration interface directly on the ELRS Backpack, accessible via WiFi from any device with a web browser (laptop, tablet, or phone). This enables:

- **Full LUA Configuration Over WiFi**: Adjust packet rate/mode, RF power, MAVLink settings, and all other ELRS parameters without needing a handset.
- **Both TX and RX Configuration**: Configure the transmitter module and connected receivers from the same interface (equivalent to the "Other Devices" menu in standard LUA).

Additionally, the **Custom SSID** feature allows you to set a custom WiFi access point name for the Backpack, making it easier to identify specific modules when multiple are in use.

## Requirements

- An ESP-based ExpressLRS TX module with integrated Backpack (e.g. RadioMaster, Happymodel, BETAFPV, etc.)
- ExpressLRS Configurator (latest version recommended)
- Git installed on your computer

## Repository URLs

- **Titan Dynamic fork of ELRS Firmware**: https://github.com/Titan-Dynamics/TitanLRS
- **Titan Dynamic fork of Backpack Firmware**: https://github.com/Titan-Dynamics/TitanLRS-Backpack

---

## Flashing the TitanLRS Firmware

The TitanLRS repositories are forks of the upstream ExpressLRS projects. Because they are not the official upstream, you must use the **LOCAL** tab in the ExpressLRS Configurator to build and flash from these repositories.

### Step 1: Clone the Repositories

Open a terminal and clone both repositories to your local machine:

```bash
git clone https://github.com/Titan-Dynamics/TitanLRS.git
git clone https://github.com/Titan-Dynamics/TitanLRS-Backpack.git
```

### Step 2: Enable Expert Mode in ExpressLRS Configurator

1. Open the **ExpressLRS Configurator**
2. Click the **Settings** item in the left-hand menu
3. Enable **Expert Mode**
4. Click back to the **Configurator** item in the left-hand menu

This reveals the **LOCAL** tab needed for building from custom repositories.

### Step 3: Flash the Main ELRS Firmware

1. In ExpressLRS Configurator, select **LOCAL** from the top tabs
2. Click **Choose Folder** and navigate to your cloned `TitanLRS` folder
3. **Important**: Select the `TitanLRS/src` subfolder (not the root folder)
4. Select your **Target** from the dropdowns
5. Configure your usual ELRS options:
   - Enter your **Binding Phrase**
   - Set **Regulatory Domain** as appropriate
   - Configure any other options as needed
6. Select your **Flashing Method** (USB, WiFi, or ETX Passthrough depending on your hardware)
7. Click **BUILD** or **FLASH** depending on your flashing method

### Step 4: Flash the Backpack Firmware

1. In ExpressLRS Configurator, select **Backpack** from the left-hand menu
2. Select the **LOCAL** tab
3. Click **Choose Folder** and navigate to your cloned `TitanLRS-Backpack` folder
4. Select the root folder (not a subfolder for Backpack)
5. Select your **Target**
6. Configure options:
   - Enter your **Binding Phrase** (should match the main firmware)
   - Optionally enter Home WiFi details for STA mode
7. Select your **Flashing Method**
8. Click **BUILD** or **FLASH** depending on your flashing method

### Important:

When you flash this firmware, the **Backpack Telemetry mode is automatically set to WiFi mode**. This means:

- The Backpack WiFi access point is **permanently enabled** after flashing
- You can immediately connect to the Backpack web interface without needing to enable WiFi via a LUA script
- This is intentional - it ensures the web-based configuration is always accessible
- If you don't want WiFi enabled on the Backpack, you can turn it off after flashing by going to the Backpack -> Telemetry option in the Web-based, or normal LUA settings.

---

## Connecting to the Backpack Web Interface

After flashing, the Backpack creates a WiFi access point, or joins your home WiFi (if configured during flashing):

| Setting | Default Value |
|---------|---------------|
| **SSID** | `ExpressLRS TX Backpack XXXXXX` (customizable) |
| **Password** | `expresslrs` (customizable) |
| **Web URL** | `http://10.0.0.1` |

If you configured Home WiFi credentials during flashing, the Backpack will connect to your home network instead. In this case, access the interface at:
- `http://elrs_txbp.local/`
- Or check your router for the assigned IP address

---

## The Backpack Web Interface

The TitanLRS Backpack web interface includes several tabs:

### Parameters Tab

This is the primary interface for configuring your ELRS system, replacing the need for LUA scripts.

![Parameters Tab](images/parameters-tab-v2.png)

#### Scanning for Devices

Device scanning happens **automatically when the page loads**. You will see "Scanning for devices..." briefly, then available devices will appear in the left panel:
- **TX Module**: Your transmitter module
- **Receivers**: Any bound and connected receivers

To manually refresh the device list, click the **Reload** button in the top-right corner of the Devices panel.

#### Navigating Parameters

The parameters are organized in a hierarchical folder structure, mirroring the standard LUA interface:

- Click the **Enter** button to the right of any folder to enter it and view its contents
- Click the **Backw** button to navigate back to the parent folder

#### Changing a Parameter

Most parameters are dropdowns with multiple options

1. Click on the parameter dropdown or field
2. Select the new value from the options presented
3. The change is applied immediately on the ELRS module

#### Status Indicators

If a TX module is selected, two status indicators will be shown below the module name:

- **RX Connected**: Green chip indicates the receiver is connected; red indicates disconnected
- **Bad/Good Packet Stats**: Shows `bad/good` packet counts for monitoring mixer sync (mimics the standard LUA)

### Network Tab

The Network tab allows you to configure WiFi settings for the Backpack.

![Network Tab](images/network-tab-v2.png)

#### Access Point SSID

You can set a **custom SSID** for the Backpack's access point:

1. Click the **Network** tab
2. Enter your desired SSID in the **Access Point Configuration** section
3. Click **Save SSID** to apply
4. Power cycle the module for changes to take effect

To reset to the default SSID:
1. Click the **Reset to Default** button below the SSID field
2. The SSID will revert to `ExpressLRS TX Backpack XXXXXX`

This is particularly useful when operating multiple modules - you can name each one based on the setup it's used with.

#### Access Point Password

You can set a **custom password** for the Backpack's WiFi access point:

1. Click the **Network** tab
2. Enter your desired password in the **Access Point Password** field (minimum 8 characters)
3. Use the eye icon to show/hide the password while typing
4. Click **Save Password** to apply
5. Power cycle the module for changes to take effect

To reset to the default password (`expresslrs`):
1. Click the **Reset to Default** button below the password field
2. Power cycle the module

---

## End-to-End Setup: MAVLink WiFi Forwarding with Web-Based Parameters

This section describes the primary use case: configuring your ELRS system for MAVLink telemetry forwarding while having full access to parameters via the web interface.

### Overview

In this configuration:
- The **Backpack** provides a WiFi access point
- Your **Ground Control Station** (Mission Planner, QGroundControl) connects to this WiFi
- **MAVLink telemetry** from the aircraft is forwarded over WiFi to the GCS
- **ELRS Parameters** can be viewed and adjusted in a browser via the same WiFi connection

### Step-by-Step Setup

#### 1. Flash Both Firmware Components

Follow the flashing instructions above to install:
- TitanLRS main firmware on your TX module
- TitanLRS-Backpack firmware on the Backpack

#### 2. Power On and Connect

1. Power on your transmitter with the ELRS TX module installed
2. On your GCS device (laptop/tablet), connect to the Backpack WiFi:
   - **SSID**: `ExpressLRS TX Backpack XXXXXX` (or your custom SSID)
   - **Password**: `expresslrs`

#### 3. Verify Parameters Configuration

1. Open a web browser and navigate to `http://10.0.0.1`
2. Go to the **Parameters** tab
3. Wait for the automatic device scan to complete
4. Select your TX module from the device list
5. Navigate to verify or adjust these settings:
   - **Packet Rate**: Select your desired link speed
   - **Link Mode**: Ensure this is set to **MAVLink**
   - **TX Power**: Set appropriate power level

#### 4. Receiver

1. Ensure that your receiver is running v4.x of the ELRS firmware
2. Power on the aircraft with the ELRS receiver
3. Wait for the link to establish (Parameters tab should show "RX Connected" with green indicator)
4. In the Backpack web interface, click the **Reload** button to refresh the device list
5. The receiver should now appear in the device list below the TX
6. Select it to view and modify receiver parameters, such as RX power

#### 5. Connect Ground Control Station

**Mission Planner**:
1. Open Mission Planner
2. Mission Planner should auto detect the MAVLink UDP stream from your craft and auto-connect

#### 6. Verify MAVLink Connectivity

1. In the Backpack web interface, go to the **MavLink** tab
2. You should see:
   - **Packets Received**: Incrementing as telemetry flows from the aircraft
   - **Packets Sent**: Incrementing as data goes to your GCS
   - **GCS IP**: Your GCS device's IP address listed

#### 7. Operating in the Field

Once configured, your typical workflow becomes:

If you need to adjust ELRS parameters:
   - Open browser to `http://10.0.0.1` or `http://elrs_txbp.local/`
   - Scan for devices
   - Make changes as needed
   - Changes apply immediately, over the air if changing RX params

---

## Troubleshooting

### Cannot Connect to Backpack WiFi

- Ensure the `Backpack -> Telemetry` option is set to `WiFi`
- If you are looking for an Access Point SSID and not seeing it, you may have Home WiFi configured and the Backpack has connected to your Router instead

### MAVLink Not Working

- Ensure the `Backpack -> Telemetry` option is set to `WiFi`
- Confirm `Link Mode` is set to `MAVLink`
- Check Ardupilot settings

### Custom SSID or Password Not Applied

- After setting a custom SSID or password, the Backpack needs to be restarted before changes take effect. Power cycle the module.

---

## Additional Notes

### Firmware Version Compatibility

This Web-Based LUA feature is built on top of ELRS `master` and as such requires `4.x` versions of the TitanLRS or ExpressLRS firmware in order to bind to receivers.
