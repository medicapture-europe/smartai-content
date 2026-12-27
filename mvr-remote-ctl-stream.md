# Remote Access to MVR and MTR series devices

MVR device can be controlled remotely from the external PC browser to perform "MVR Remote Configuration" by administrator IT personel; from a web browser showing the recorder's whole screen with **Remote Control** (FW 261226+, see Remote Control below); from the remote tablet or smartphone with the MVR Remote App installed for users and administrators; from remote IT device via APIs. Remote Access is disabled by default and may be enabled from Settings / Connections / Remote Access screen: tap slider to enable Remote Access and enter password. When enabled, device can be accessed using IP address and port 3333\. Full URL is shown on the screen. Note to MVR Lite (MVR400): For remote access to MVR Lite (MVR400), the Connect Package needs to be installed (consisting of the USB-LAN adapter and Network activation key).

### MVR Remote Configuration of MVR and MTR series devices

MVR Remote Configuration is intended for use by IT administrators and allows users to browse all settings and manage files on all storages (watch, delete, download) by using a Web browser. You can also update the MVR firmware remotely, and in the System category save the device's settings backup (**Save settings**, a `.mvrbackup` file with settings, report images, custom AI models and uploaded web apps) or restore one (**Restore settings**, `.mvrbackup`, `.json` or `.yaml`; replaces the settings and signs out; from another device's backup the device keeps its Activation Keys, IP address, hostname, name, location and DICOM AE titles, FW 261226+; see recorder-features.md, Settings Backup and Restore). Activate Remote Configuration at ► Settings ► Advanced ► Connections ► Remote Access screen: tap slider to activate, create new password, node IP address of the device. Press the home button to close the Settings menu. The MVR needs to be on the home screen for remote access. Connect your PC or portable device to the same LAN or Wi-Fi as your MVR recorder. Connection can only be established when your MVR is in idle – at the home screen. The connection cannot be started during an open study, when the Archive is open etc. Open a web browser on your PC or portable device and type in the device address, shown on MVR Remote Access Settings, example: [http://192.168.1.233:3333/config](http://192.168.1.233:3333/config) and enter password. Once the MVR recorder is under Remote Configuration, it cannot be operated and will show a corresponding message. Logout the MVR Remote Configuration when you finished your tasks. The MVR recorder can now be operated normally again. **Note:** You cannot log in to your MVR when it is in use for recording. Any active study (recording session) must be closed and finished first. Remote access is granted when the MVR displays the home screen, i.e., the start screen after booting.

**Search settings** (FW 261226+): type at least two characters in the field above the list of categories to find a setting by its name, description or options. Only categories with a match stay in the list, and the matching settings are marked. Details: mvr-settings-reference.md, Search settings.

#### Remote configuration troubleshooting of MVR and MTR series devices: Login after firmware upgrade is not possible anymore.

**Reason:** Your MVR recorder is set to Auto-IP in Network settings. After the firmware upgrade, the device address for Remote Access changed.

- Check the new Device address.  
- Go to: ► Settings ► Advanced ► Remote Access If you want your MVR recorder to operate with a fixed device address, please change the network settings from Auto IP to Manual IP.  
- Go to: ► Settings ► Advanced ► Connections ► Network  
- Obtain your IT administrator’s device IP address and enter it in the Manual IP Setup section.  
- Press Set to confirm.

#### The recorder's home page in a web browser (FW 261226+, MVR435/436/450/460, MTR133/156/245)

Open the recorder's address in a browser: `https://<recorder address>:3334`, or `http://<recorder address>:3333` with **Use https** off. **Remote Access** must be on. The home page needs no sign-in. It shows the model, institution, department, location, device name and Device ID of the recorder, and has 4 entries:

| Entry | Address | What it is for |
|---|---|---|
| **Remote Configuration** | `/config` | Settings, files and firmware for IT administrators |
| **Video stream** | `/stream` | Live video of this recorder's study |
| **All Recorders** | `/recorders` | Find the recorders on the network and watch the live video of up to 4 of them |
| **Remote Control** | `/screen` | See and operate the recorder's whole screen (HTTPS only) |

The **Home** button in the header of every page leads back to the home page.

#### All Recorders: find the recorders on the network (FW 261226+, MVR435/436/450/460, MTR133/156/245)

Open the recorder's address in a browser (e.g. https://192.168.1.233:3334) and click **All Recorders** (or open https://192.168.1.233:3334/recorders directly). Sign in with the Remote Access password, the API password or a user account of this recorder. The search opens by itself when no recorder is chosen yet; later, open it with the **Find recorders** button in the header. After a sign-in with a user name, the search also asks for the Remote Access or API password.

Enter the network, such as **192.168.1.0/24** or **192.168.1.0/255.255.255.0**, and press **Search**. The table lists every recorder found with its **IP address, hostname, Device ID, model, app version, department, location and device name**.

- Click an IP address to open that recorder's web page in a new tab.
- Tick a recorder, or click its row, to choose it for live video (up to 4, see below).
- Remote Access must be enabled on each recorder to be found.
- The search does not take over the recorder's screen and works while someone else is signed in.

#### All Recorders: watch the live video of up to 4 recorders at once (FW 261226+, MVR435/436/450/460, MTR133/156/245)

For one supervisor who watches several rooms: the **All Recorders** page shows the live video of up to 4 recorders in a 2 × 2 grid. Choose them in the search (see above) and press **Show live video**. Click a picture to enlarge it, with the others beside it; click again or press Esc to go back. The browser remembers the chosen recorders, but no passwords.

**Requirements:** Remote Access on the recorder whose page is open; Remote Access, Streaming and an active study on each recorder to watch. All videos come through the recorder whose page is open, so there is only one address to open and one certificate to accept. This needs no video encoder on that recorder.

- **Passwords:** the sign-in is tried on every chosen recorder. A recorder that refuses it asks for its own user name and password in its picture. Passwords are kept only until the page is closed.
- **Allow:** without **Always allow**, each recorder asks its operator once per study, and the picture shows "Waiting for Allow at the recorder". After a denial or no answer, press **Ask again**. For unattended rooms, turn on **Always allow** on each recorder (Settings → Advanced → Connections → Remote Access → Streaming).
- **Sound:** off at first, then only from the enlarged picture.
- **Interruptions:** a lost camera signal, the end of a study or a lost connection shows only in that recorder's picture, which recovers by itself. A picture that stands still for 5 seconds is darkened.
- **Hidden page:** the videos stop after 30 seconds in the background and continue when the page is shown again. After 15 minutes the page signs out.
- **Second supervisor:** sign in with a different user account, or open the page of another recorder. Use only one All Recorders tab per browser.
- **Audit Trail:** the recorder whose page is open lists the start and stop of each video (System category). The watched recorders see that recorder's address as the viewer.

| Message or symptom in All Recorders | Cause and fix |
|---|---|
| No picture: "No study", "Video streaming is off" or "No connection" | Check Remote Access, Streaming and an active study on that recorder |
| "Waiting for Allow at the recorder" | Someone at that recorder must tap Allow, or turn on Always allow there |
| "Another recorder at this address" | The IP address now belongs to a different recorder: search again and choose it again |

#### Open a recorder by its name instead of its IP address (FW 261226+, MVR435/436/450/460, MTR133/156/245)

Open `https://<hostname>.local:3334` (or `http://<hostname>.local:3333` with **Use https** off), for example https://MVR1.local:3334. **Remote Access** must be on.

- **Set the hostname** in the browser Remote Configuration, **System → Hostname**. Letters, digits and single hyphens inside, at most 63 characters. Without a custom name it is `MVR-<Device ID>`.
- It works only when the computer and the recorder are in the **same subnet**, and some hospital networks block it (mDNS, UDP port 5353). In other subnets, ask IT for an entry in the hospital's DNS, or use the IP address.
- The browser's certificate warning is the same as with the IP address.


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


# Remote Control: see and control the recorder's whole screen from a web browser

Available from **FW 261226** on MVR435, MVR436, MVR450, MVR460, MTR133, MTR156 and MTR245. The Snapshot and Record buttons are off by default: turn on **Allow record remote control** to show them.

Remote Control shows the recorder's whole screen in a web browser on a PC, Mac, tablet or phone, plays its sound, and lets the remote person operate it with mouse, touch and keyboard. Nothing is installed on the PC or tablet. It works at any time, with or without a study, and also on recorders without a screen attached.

**Which remote feature is which:**

| Feature | Address or app | What it is for | Local use of the recorder |
|---|---|---|---|
| **Remote Control** (FW 261226+) | `https://<recorder address>:3334/screen` | See, hear and operate the whole screen in a browser | Continues; both sides see and operate the same screen |
| **MVR Remote Configuration** | `:3333/config` | Settings, files and firmware for IT administrators | Blocked during the session; needs the home screen |
| **Streaming** (Video stream) | `:3333/stream` | Watch the live camera video of a study, up to 4 viewers, no control | Continues |
| **All Recorders** (FW 261226+) | `/recorders` | Find the recorders on the network; watch the live video of up to 4 of them, no control | Continues |
| **MVR Remote App** | Android app | Operate the recorder from an Android tablet or phone | See MVR Remote App above |

## Turn on Remote Control

On the recorder: **Settings → Advanced → Connections → Remote Access**. Turn on **Remote access** and **Use https**, then **Remote Control** (next to Streaming). Its options show once it is on. The same settings are in the browser Remote Configuration (`/config`, Remote access), for recorders without a screen.

| Setting | What it does | Default |
|---|---|---|
| **Remote Control** | Allows sessions | Off |
| **Ask on device** | Someone at the recorder must allow each session. Turn off for recorders without a screen | On |
| **Sound** | Sends what the speakers play: video and audio playback, the recorder's own sounds, and, with audio monitoring on, the microphone. Other Android system sounds are not sent | On |
| **Remote Control resolution** | 1080p, 720p or 480p; only sizes up to the display's are offered | 720p |
| **Remote Control frame rate** | 60, 30, 15 or 5 fps; 60 fps uses twice the video encoder capacity of 30 fps | 30 fps |
| **Remote Control quality** | Normal, or Super (4 times the bitrate, for a fast network) | Normal |
| **Allow record remote control** | Shows the Snapshot and Record buttons in the browser. Turned off during a session, it stops and saves a running recording | Off |

**HTTPS is required.** Without it the settings show "Remote Control needs HTTPS: turn on Use HTTPS" and every session is refused.

## Connect with Remote Control

1. Open `https://<recorder address>:3334/screen` (e.g. https://192.168.1.233:3334/screen), or the **Remote Control** link on the recorder's home page in the browser. The recorder's certificate is self-signed: accept the browser's warning once.
2. Sign in with a user account of role **Administrator** or **User**, or with an empty user name and the Remote Access password. **Guests** and the API password are refused.
3. With **Ask on device** on, the recorder asks for 60 seconds whether to allow this user and address to view and control the screen and use its clipboard. Anyone at the recorder may answer; no sign-in is needed there.
4. While the session runs, a banner on the recorder shows the user and address. Its **End** button stops the session. Drag the banner if it covers something.

Browsers: current Chrome, Edge, Firefox and Safari (macOS; iPhone and iPad with iOS 17.1 or later).

## Remote Control mouse, touch and keyboard

| On the PC or tablet | On the recorder |
|---|---|
| Click or touch | Tap |
| Drag | Swipe |
| Several fingers (tablet) | Multi-touch, e.g. pinch to zoom |
| Trackpad pinch, or Ctrl + mouse wheel | Pinch to zoom around the pointer |
| Mouse wheel | Scroll |
| Right click, or toolbar **Back** | Back |
| Typing | Typed with the PC's keyboard layout, any language |
| Ctrl/Alt/Shift combinations, arrows, Enter, Esc, function keys | Sent as keys |
| Ctrl+V (⌘V on a Mac) | Pastes the PC's clipboard into the focused field |
| Copy on the recorder | Arrives in the PC's clipboard; if the browser wants a click, use **Copy device clipboard** |

Click the picture first so that it receives the keyboard. Home, Power, Windows/Command key shortcuts and Alt+Tab are not sent. In fullscreen, Esc goes to the recorder where the browser allows it (hold Esc to leave fullscreen).

The toolbar has Back, Snapshot and Record (only with **Allow record remote control** on), sound on/off, fullscreen and End. On iPhone, fullscreen fills the browser window instead; the top-right button leaves it.

## Remote Control Snapshot and Record

- **Off by default:** the Snapshot and Record buttons are shown only when **Allow record remote control** is on (Settings → Advanced → Connections → Remote Access).
- **Snapshot** downloads the picture to the PC as `snapshot_<date>_<time>.png`.
- **Record** saves the picture and sound on the PC as an MP4 file (H.264, with AAC sound when sound is sent): `remote_control_<date>_<time>.mp4`. Press it again to stop and save. The recording is also saved when the session ends or when **Allow record remote control** is turned off during the session. Long recordings are split into files of 250 MB each, with a gap of up to a second between files.
- Nothing is recorded on the recorder. The files on the PC can show patient information: handle them according to local data security regulations.
- The files are copies of the screen at the Remote Control resolution.

## When a Remote Control session ends

- **End** on the web page or on the recorder's banner.
- The page is closed, or the connection is lost for 45 seconds.
- 15 minutes without any input.
- Remote Control is turned off, or the recorder's web server stops.

## Remote Control rules and security

- Off by default, HTTPS only, administrator or user role only.
- **One session at a time.** Another sign-in gets "Remote Control is in use by <user>".
- The remote person is not signed in to the recorder itself. If the recorder shows its login screen, sign in there as at the device.
- A session does not interrupt a study, streaming or Remote Configuration.
- Every session is in the **Audit Trail**, System category: started, ended (with the reason), denied, or not allowed in time, each with user and address.

## Remote Control and video encoder capacity

Remote Control uses a video encoder of its own, in addition to recording and streaming. How the capacity (two 4K60 videos in total) is used up is explained in "Video encoder capacity: recording, streaming and Remote Control" below.

No setting is refused because of encoder capacity: the settings only show a warning. If no encoder is free when a session starts, the session ends with "the picture can't start (video encoders busy?)". Lower the Remote Control resolution or frame rate, or the recording settings.

## Remote Control delay (latency)

The browser keeps the picture about 0.1–0.2 s behind the newest picture it has received; the recorder's encoding and the network come on top. Sound adds about 0.1 s: turn **Sound** off in the settings for the quickest response.

## Remote Control troubleshooting

| Message or symptom | Cause and fix |
|---|---|
| "Remote Control needs HTTPS" | Turn on Use https in Remote Access and open the page at its `https://…:3334` address |
| "Remote Control is off" | Turn on Remote Control in Remote Access |
| "This account can't use Remote Control" | Sign in as an administrator or user, not as a guest |
| "Remote Control is in use by …" | Someone else has a session; they or someone at the recorder must end it |
| "Not allowed: denied at the device" / "not allowed at the device in time" | Ask someone at the recorder to tap Allow, or turn off Ask on device |
| "the picture can't start (video encoders busy?)" | See Remote Control and video encoder capacity above |
| No Snapshot and Record buttons in the toolbar | They are off by default: turn on **Allow record remote control** in Remote Access |
| No sound | Sound is off in the settings, or the browser muted it: use the sound button |
| Text copied in another app on the recorder doesn't reach the PC | Android lets only the app in front read the clipboard; copying inside the MVR app works |
| "This browser does not support the required video codec" | Use a current Chrome, Edge, Firefox or Safari |
| Picture is soft or text is hard to read | Raise Remote Control resolution or set quality to Super |
| Picture lags | Turn Sound off, lower the frame rate or resolution, or set quality to Normal |
| Picture stutters at 60 fps | The network or the PC can't keep up: use 30 fps |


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
- **Area of Interest (AOI)** (FW 261226+): when an AOI is set on the recorder, the stream shows only the AOI (before FW 261226 it showed the whole picture). Changing the AOI interrupts the stream for about 2 seconds.
- **Camera signal lost** (FW 261226+): the stream page shows a large "No video signal" until the signal is back.
- All viewers share one stream encoder. Changed stream settings apply when streaming starts again after the last viewer left.
- The remote-control live preview (MVR Remote App, API `study/video`) uses the same stream settings and, from FW 261226, also shows only the AOI.
- Viewing options on the WEB browser:
  - Full-screen view
  - Picture-in-picture overlay
  - Snapshot (downloads a PNG file)
  - Record (FW 261226+, only when **Allow record stream** is on in Settings → Advanced → Connections → Remote Access, default Off): saves the live video on the PC as `live_video_<date>_<time>.mp4`; also saved when the study ends, the camera signal is lost or the AOI is changed. Nothing is recorded on the recorder.
- Maximum simultaneous stream viewers: **4**. A viewer is identified by user name and IP address and can watch one stream at a time; a 5th viewer is refused.
- Streaming never slows down recording. A viewer whose network is too slow skips frames until the next key frame, without affecting the other viewers. A viewer that disconnects is removed from the viewer list at once; a viewer that stays connected but receives nothing for 30 seconds is dropped, freeing its place.

## Video encoder capacity: recording, streaming and Remote Control

The video encoders of the recorder handle **two 4K60 videos at the same time** in total (2× 4K60). Recording, streaming and Remote Control share this capacity.

**How much one video uses** depends on its resolution and frame rate (pixels per second), not on its bitrate or quality. 4K60 = 1.0, and the total available is 2.0:

| Encoded video | 60 fps | 30 fps | 15 fps |
|---|---|---|---|
| 2160p (4K) | 1.0 | 0.5 | 0.25 |
| 1080p | 0.25 | 0.125 | 0.06 |
| 720p | 0.11 | 0.06 | 0.03 |
| 480p | 0.05 | 0.025 | 0.01 |

**What uses an encoder:**

- **Recording to one storage:** one encoder.
- **Dual storage, same recording settings** (FW 261226+): **one shared encoder**. The video is encoded once and written to both storages, so the second storage uses no extra capacity. This applies when both files come out with the same resolution, frame rate, codec and bitrate, e.g. both storages at 2160p. Different resolution limits also share when the result is the same, e.g. limits 2160p and 1080p with a 1080p camera.
- **Dual storage, different settings** (e.g. 2160p + 1080p): one encoder per storage. Before FW 261226 dual storage always used two encoders.
- **Parallel recording** of two cameras (single storage only): one encoder per camera.
- **Streaming:** one encoder for all viewers; more viewers use more network, not more encoder capacity. With stream sound allowed, the MVR Remote App live preview uses a separate encoder with the same stream settings; the warning does not count it.
- **Remote Control** (FW 261226+): one encoder of its own.

**The warning.** When the settings may need more than 2.0, an amber warning is shown at the top of the settings screens **Remote Access**, **Storage** (resolution limits) and **Video Input** (parallel recording): "Recording with streaming or Remote Control may exceed the video encoders (2× 4K60)". The browser remote configuration shows the same message after saving one of these settings. It is only a warning and changes nothing.

The warning is an estimate for the worst case (FW 261226+):

- total = recording + the bigger one of streaming and Remote Control (they are not expected to be used at the same time; if they are, both use capacity);
- recording is counted at 60 fps with a 4K camera (1080p on recorders without the 4K function), whatever camera is connected;
- storages with the same resolution limit count once; parallel recording counts twice;
- it appears only when streaming or Remote Control is enabled.

| Recording | Streaming or Remote Control | Total | Warning |
|---|---|---|---|
| One storage 2160p | Stream 2160p60 | 1.0 + 1.0 = 2.0 | No |
| Two storages, both 2160p | Stream 2160p60 | 1.0 + 1.0 = 2.0 | No |
| Storages 2160p + 1080p | Stream or Remote Control 1080p60 | 1.25 + 0.25 = 1.5 | No |
| Storages 2160p + 1080p | Stream 2160p60 | 1.25 + 1.0 = 2.25 | Yes |
| Parallel recording at 2160p | Any | 2.0 + any | Yes |

**If the capacity is exceeded,** the video that starts last (recording, stream or Remote Control) may fail to start. To free capacity: set both storages to the same resolution, lower the stream or Remote Control resolution or frame rate, lower a storage's recording resolution, or turn off parallel recording.

## Requirements

- MVR Firmware version 220116 (or later); stream resolution, frame rate and quality settings, 4K streaming and the 4-viewer handling described above need FW 261226 or later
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
   - Optional: Turn on **Allow record stream** (FW 261226+, default Off) to let viewers record the stream in their browser.
   - Optional: Set Stream resolution, Stream frame rate and Stream quality (see Streaming Features). Watch for the amber encoder warning at the top of the screen.
   - Disable "Stamp function in pictures and videos" to protect patient anonymity: Settings → Video/Audio → Video Input.

## User Instructions for Streaming on MVR and MTR series devices

1. Start a study with live camera video on the MVR recorder screen.
2. Open a WEB browser on a remote device and enter the IP address of the MVR recorder with /stream extension (e.g., http://192.168.2.108:3333/stream).
3. Request to join the streaming session by entering your User Account information.
4. Wait for the MVR operator's acceptance; the stream will then be active.
5. Adjust settings (full-screen, audio, etc.) as needed and terminate the stream when finished. A new stream requires a new login.

MVR operators can view the list of connected viewers and selectively disconnect any viewer during the live stream.
