# Remote Access to MVR and MTR series devices

MVR device can be controlled remotely from the external PC browser to perform "MVR Remote Configuration" by administrator IT personel; from the remote tablet or smartphone with the MVR Remote App installed for users and administrators; from remote IT device via APIs. Remote Access is disabled by default and may be enabled from Settings / Connections / Remote Access screen: tap slider to enable Remote Access and enter password. When enabled, device can be accessed using IP address and port 3333\. Full URL is shown on the screen. Note to MVR Lite (MVR400): For remote access to MVR Lite (MVR400), the Connect Package needs to be installed (consisting of the USB-LAN adapter and Network activation key).

### MVR Remote Configuration of MVR and MTR series devices

MVR Remote Configuration is intended for use by IT administrators and allows users to browse all settings and manage files on all storages (watch, delete, download) by using a Web browser. You can also update the MVR firmware remotely, and in the System category save the device's settings backup (**Save settings**, a `.mvrbackup` file with settings, report images, custom AI models and uploaded web apps) or restore one (**Restore settings**, `.mvrbackup`, `.json` or `.yaml`; replaces the settings and signs out; from another device's backup the device keeps its Activation Keys, IP address, hostname, name, location and DICOM AE titles, FW 261210+; see recorder-features.md, Settings Backup and Restore). Activate Remote Configuration at ► Settings ► Advanced ► Connections ► Remote Access screen: tap slider to activate, create new password, node IP address of the device. Press the home button to close the Settings menu. The MVR needs to be on the home screen for remote access. Connect your PC or portable device to the same LAN or Wi-Fi as your MVR recorder. Connection can only be established when your MVR is in idle – at the home screen. The connection cannot be started during an open study, when the Archive is open etc. Open a web browser on your PC or portable device and type in the device address, shown on MVR Remote Access Settings, example: [http://192.168.1.233:3333/config](http://192.168.1.233:3333/config) and enter password. Once the MVR recorder is under Remote Configuration, it cannot be operated and will show a corresponding message. Logout the MVR Remote Configuration when you finished your tasks. The MVR recorder can now be operated normally again. **Note:** You cannot log in to your MVR when it is in use for recording. Any active study (recording session) must be closed and finished first. Remote access is granted when the MVR displays the home screen, i.e., the start screen after booting.

#### Remote configuration troubleshooting of MVR and MTR series devices: Login after firmware upgrade is not possible anymore.

**Reason:** Your MVR recorder is set to Auto-IP in Network settings. After the firmware upgrade, the device address for Remote Access changed.

- Check the new Device address.  
- Go to: ► Settings ► Advanced ► Remote Access If you want your MVR recorder to operate with a fixed device address, please change the network settings from Auto IP to Manual IP.  
- Go to: ► Settings ► Advanced ► Connections ► Network  
- Obtain your IT administrator’s device IP address and enter it in the Manual IP Setup section.  
- Press Set to confirm.

#### Find Devices: list all recorders on the network (FW 261210+, MVR435/436/450/460, MTR133/156/245)

Open the device address in a browser (e.g. http://192.168.1.233:3333) and click **Find Devices** (or open http://192.168.1.233:3333/devices directly). No password is needed. Enter the network, such as **192.168.1.0/24** or **192.168.1.0/255.255.255.0**, and press **Search**. The table lists every recorder found with its **IP address, serial number, model, app version, department, location and device name**. Click a recorder to open its web page. Remote Access must be enabled on each recorder to be found.


## MVR Remote App

**Description**: MVR Remote App is the software product of MediCapture, intended to be installed on the user's Android device (smartphone or tablet) to provide remote (wired or wireless) control and monitoring of MediCapture's MVR and MTR medical video recorders.

**Advantages**: flexibility and convenience for medical professionals while using MediCapture's medical video recorders.

**Compatibility**: Android 6.0 and newer devices.

**Availability**: MediCapture website, link:

**Price**: free

**REMOTE OPERATION**: Your tablet will serve as a full remote control that is both ergonomic and efficient.

**REMOTE MVR MANAGER**: Browse and review all patient files, annotate, zoom, report and print. Manage the complete archive of your MVR recorder.

**IT REMOTE ACCESS**: Access your MVR device through the hospital facility network for remote maintenance, set up or equipment upgrades.

**Additional Information**: MediCapture Medical Recorder hardware required: MVR/MTR-series recorder. Note: MVR Lite requires the additional Connect Upgrade Package for network connectivity. Please contact MediCapture for more information.

## Remote Tablet Use Instruction

This document describes the remote control of the MVR and MTR series medical video recorders via a remote device (Android tablet) through the MVR Remote App and local archive management through the MVR Local Archive and contains user and administrator instructions.

Android remote devices (tablets) can be used for external control.

MediCapture recommends connecting a pre-installed and tested MediCapture tablet. Example: TBHI9PRO – MVR Remote Tablet.

**Note:** A system administrator must perform wireless and wired connection setup of a tablet to MVR series device. When using the tablet as a handhold remote control, your tablet must communicate wirelessly with your MVR recorder.

### Using a tablet as an external touchscreen monitor (USB cable connection)

Connecting a tablet as an external touchscreen monitor via USB connection is possible with all types of the MVR/MTR series recorders.

Connecting a tablet via a USB cable is constantly charged as long as the MVR recorder remains powered. It is not necessary to create a User Account and not necessary to activate Remote Access on your MVR. The tablet remains permanently connected and is immediately ready for viewing, operation, and charging. Ensure that a USB cable is connected between the rear USB connection of your MVR recorder and your tablet.

### Operating the MVR Remote App

• Turn on your MVR recorder. • Turn on the tablet. • Open the MVR Remote App. • Check whether the login field is active or grayed out. • If your Login field is grayed out, tap on USB tethering. • Make sure that USB tethering is activated on the tablet. • Close this Settings screen. • Select the connected MVR device on the left and tap on login • Tap on LOG IN. The tablet shows the entire User Interface of your MVR now. Operate your recording device as usual. Start a new study or use the Archive to manage your stored data. The tablet works as an external touchscreen monitor.

### Exiting the MVR Remote App

After you finish your recording session and manage your Archive, go to the MVR home screen and then LOG OUT.

### Standby Mode

It is recommended to leave both devices switched on. The energy consumption of this Tablet Remote System is low. Leaving both devices on has the advantage that the tablet is always charged via USB. If you want to turn off the Tablet Remote System, please turn off both units (Tablet and MVR). The tablet should be powered off entirely, not left in standby mode.

### Using a tablet as handheld Remote control

Direct connection of a tablet as a handheld remote control is possible with MVR/MTR devices with networking capabilities: Note to MVR Lite (MVR400: To operate MVR Lite wirelessly, the Connect Package needs to be installed. It consists of a Network activation key and a USB to a Network adapter. MVR Lite needs to be connected to a WiFi router via LAN.

### Preparations for use

Activated settings on your MVR recorder:

* Remote Access needs to be activated in Advanced Setting for Connections.
* User Account. To ensure that remote control on a handheld device is performed by authorized personnel only, your administrator has activated User Accounts with individual passwords. At least one user account is activated. Activated settings on your tablet.
* WiFi: Two options are possible:

  * A: WiFi connection to a WiFi router. WiFi is On, and the tablet is connected to the same router as your MVR recorder.
  * B: Turn On a WiFi hotspot on tablet. Connected MVR recorder to this hotspot. Do not turn off your tablet completely; this connection may get lost.

### Operating the MVR Remote App

• Turn on the MVR Recorder • Make sure the MVR shows the home screen • Turn on the tablet • Open the MVR Remote App • Select the connected MVR device on the left. • Choose the method for login your administrator has prepared. 1. The general Remote Access password only or 2. A User Account name and the password • Tap on LOG IN.

The tablet shows the entire User Interface of your MVR now. Operate your recording device as usual. Start a new study or use the Archive to manage your stored data. Note: Since you are now working in user account mode, the MVR will automatically stop the application after 10 minutes, and no recording session has been started to prevent unauthorized access to data.

### Exiting the MVR Remote App

• After you finish your recording session and manage your Archive, go to the MVR home screen and then LOG OUT.

### Standby Mode

It is recommended to leave both devices switched on. The energy consumption of the Tablet Remote System is low. Leaving both devices on has the advantage that the WiFi connection remains active. Remember to charge your wireless tablet every time it is not in use.

## Downloading data to the tablet

**Important note:** When copying information from your MVR to the tablet, sensitive data will be stored on the tablet. You, as the operator, take complete responsibility for handling this data correctly, according to local data security regulations. Your administrator must have enabled this feature, Local storage, in the MVR settings.

### Copy of studies from the MVR recorder to the tablet

Not applicable to MVR Lite. When managing data in the MVR Archive, you can copy complete studies, individual/multiple pictures, or videos to the tablet´s internal storage. Archive: • Select the storage you want to copy from, for example, USB storage • Tap on Copy • Choose the tablet as the storage destination • Tap on Continue • Wait for the Success message after the copying process.

### MVR LOCAL ARCHIVE: Reviewing stored data on the tablet

After you close the MVR Remote App, Open the App MVR local archive. You can view and edit the stored data on the tablet in the same way as you are used to from your MVR recorder. Patient data can also be edited locally.

### Remote App installation and update

**MVR recorder firmware:** Please ensure the latest firmware is installed on your MVR recorder.

The MVR Remote App needs to be installed on the tablet. The latest version of the MVR Remote App can be found on MediCapture website. Download the MVR Remote.apk file, copy it to a USB stick, and connect the USB stick to your tablet (you may need a USB type A to USB type C adapter); Browse the USB stick and tap on the .apk file to install or update the app.


# Medical Video Recorder Streaming Setup and User Guide for MVR and MTR series devices

## Overview of Video Streaming for MVR and MTR series devices

Video streaming enables external viewers to watch live studies from the MVR recorder with low latency. Utilizing FMP4 (Fragmented MP4) over TCP/IP technology, streaming is accessible on most JavaScript-enabled browsers without additional infrastructure. 

Using FMP4 over TCP/IP for video streaming has several advantages compared to typical UDP:

- No need for special network equipment or setup.
- Enhanced reliability with error correction and retransmission due to TCP's connection-oriented nature, while UDP, being connectionless, may result in a less reliable streaming experience with packet loss and artifacts.
- Better firewall and NAT compatibility, facilitating access to clients behind firewalls.
- Increased scalability through CDNs and cloud-based services, which can distribute the stream to a larger audience with lower latency and improved reliability, whereas UDP may face difficulties with CDN support.

If audio settings are enabled and a microphone connected, audio playback is also available. Streaming is primarily for educational, training, or consultation purposes and is not intended for diagnostic use.

Streaming activation is secure, requiring a password-protected user account on the MVR recorder and active confirmation from the MVR operator. The MVR operator can terminate the stream at any time.

## Streaming Features of MVR and MTR series devices

- Video: **H.264** in fragmented MP4, always H.264 also when recordings use HEVC (best browser compatibility). Audio: AAC, if enabled.
- **Stream resolution** (setting): **2160p (4K), 1080p, 720p (default), 480p**. This is a maximum: the stream is never larger than the camera input (a 1080p camera with the 2160p setting streams 1080p).
- **Stream frame rate** (setting): **60, 30 (default), 15 fps**. A maximum as well, never above the camera's (a 50 Hz input at 30 fps streams 25 fps; at 15 fps, 12.5 fps).
- **Stream quality** (setting): **Normal** (default) streams at a quarter of the recording bitrate for the same size and frame rate; **Super** streams at the full recording bitrate, e.g. for remote presentations, and needs a fast network. The recording settings Video codec (HEVC) and Super quality do not change the stream.
- Typical stream bitrates (variable bitrate; a still picture needs less):

  | Stream setting | Normal | Super |
  |---|---|---|
  | 2160p 60 fps | 8 Mbit/s | 32 Mbit/s |
  | 1080p 30 fps | 2 Mbit/s | 8 Mbit/s |
  | 720p 30 fps (default) | 1 Mbit/s | 4 Mbit/s |
  | 480p 15 fps | 0.2 Mbit/s | 0.75 Mbit/s |

  The bitrate is per viewer: 4 viewers of a 4K60 Super stream need about 128 Mbit/s from the recorder.
- All viewers share one stream encoder. Changed stream settings apply when streaming starts again after the last viewer left.
- The remote-control live preview (MVR Remote App, API `study/video`) uses the same stream settings.
- Viewing options on the WEB browser:
  - Full-screen view
  - Picture-in-picture overlay
  - Snapshot option (if supported by the browser with right mouse button function)
- Maximum simultaneous stream viewers: **4**. A viewer is identified by user name and IP address and can watch one stream at a time; a 5th viewer is refused.
- Streaming never slows down recording. A viewer whose network is too slow skips frames until the next key frame, without affecting the other viewers. A viewer that disconnects is removed from the viewer list at once; a viewer that stays connected but receives nothing for 30 seconds is dropped, freeing its place.

## Stream settings and recording: encoder capacity

The video encoders of the recorder handle **two 4K60 videos at the same time** in total. Recording to two storages (dual storage) or parallel recording of two cameras, at 4K, together with a high stream setting can need more. The recorder then shows an amber warning at the top of the settings screens **Remote Access**, **Storage** (resolution limits) and **Video Input** (parallel recording): "Recording and streaming may exceed the video encoders (2× 4K60)". The browser remote configuration shows the same message after saving one of these settings. The warning assumes a 4K 60 Hz camera and changes nothing; to clear it, lower the stream resolution or frame rate, lower a storage's recording resolution, or turn off dual storage or parallel recording.

Examples: 4K + 1080p storages with a 1080p60 stream: no warning. 4K + 1080p storages with a 2160p60 stream: warning. Two 4K storages, or 4K with parallel recording: warning with any stream setting.

## Requirements

- MVR Firmware version 220116 (or later); stream resolution, frame rate and quality settings, 4K streaming and the 4-viewer handling described above need firmware later than 261209
- Streaming activation on a PC/laptop via network and mobile devices using WiFi
- Recommended WEB browsers: Google Chrome, Microsoft Edge, Safari and Firefox. Tested 4K60 playback: Chrome and Safari on iPhone, Chrome on PC. iPhone needs iOS 17.1 or later.
- The browser checks the stream's H.264 profile and level before playing; if it cannot play the stream (e.g. an older device at 4K), it says so: choose a lower stream resolution.

## Administrator Streaming Setup for MVR and MTR series devices

1. Connect the MVR recorder and streaming device to the same network (either LAN or WiFi).
   - For LAN, check network settings on the MVR device: Settings → Advanced → Connections → Network.
   - For WiFi, enable and connect to your WiFi network: Settings → Advanced → Connections → WiFi.
2. Enable user accounts for data protection: Settings → Advanced → User accounts.
   - Create multiple user accounts as needed.
   - Remember user account login information; MediCapture does not have a master password for unlocking.
   - Optional: Protect "Advanced Settings" with an administrator password.
   - Assign user roles in Settings → Advanced → User accounts (recommended: GUEST for stream viewers).
3. Activate Streaming on the MVR: Settings → Advanced → Connections → Remote Access.
   - Enable Remote access and Streaming.
   - Note the displayed IP address (e.g., http://192.168.2.108:3333) and provide it to each user/client.
   - Optional: Enable "Always allow" for trusted environments.
   - Optional: Enable audio if a microphone is connected.
   - Optional: Set Stream resolution, Stream frame rate and Stream quality (see Streaming Features). Watch for the amber encoder warning at the top of the screen.
   - Disable "Stamp function in pictures and videos" to protect patient anonymity: Settings → Video/Audio → Video Input.

## User Instructions for Streaming on MVR and MTR series devices

1. Start a study with live camera video on the MVR recorder screen.
2. Open a WEB browser on a remote device and enter the IP address of the MVR recorder with /stream extension (e.g., http://192.168.2.108:3333/stream).
3. Request to join the streaming session by entering your User Account information.
4. Wait for the MVR operator's acceptance; the stream will then be active.
5. Adjust settings (full-screen, audio, etc.) as needed and terminate the stream when finished. A new stream requires a new login.

MVR operators can view the list of connected viewers and selectively disconnect any viewer during the live stream.
