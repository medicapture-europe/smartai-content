# Structure of Settings of MVR and MTR series devices

Settings: Video/Audio, System, Archive, Advanced.

## Search settings: find a setting by name (FW 261226+, MVR435/436/450/460, MTR133/156/245)

There are many settings; use **Search settings** when you don't know where one is.

**On the recorder:** tap the **magnifier icon** in the header of any Settings screen, left of the Home icon. Type at least two characters.

- The results are single settings, each shown with its place in the menu (e.g. Advanced › Connections).
- Tap a result: its screen opens, scrolls to the setting and flashes it. If the setting is currently hidden because a feature is off, the switch it depends on is shown instead. Back returns to the results.
- Settings for administrators are listed with a lock and need administrator access to open. Guests have no search, as they have no access to Settings.

**In the browser (MVR Remote Configuration):** type in the **Search settings** field above the list of categories.

- Only categories with a match stay in the list, each with its number of matches; the matching settings are marked in the open category.
- Enter opens the first category found; Esc or the cross clears the search.

**What is searched:** names, descriptions and selectable options of settings (e.g. "pdf" finds Auto report in the browser), but not the values you entered, such as an IP address or a server name. Two characters match only the start of a word, three or more match anywhere; upper/lower case and accents don't matter. On the recorder, "dicom" also finds the PACS and Worklist settings and "aiscope" the AI model settings. The Settings screens on the recorder are in English, so search there in English.

## Settings menu structure

Video/Audio

- Video Input
  Video Input
  
  - Selecting and renaming Video Input 1 and Video Input 2.
  - Selecting the resolution of the USB cameras
  - aiScope model selection
  - Stamp function in pictures and videos: Off/On, stamp position, patient info to display in the stamp: None, Personal. ID, All.
  - Picture in Picture: Off/On, position, size: 10%, 15%, 20%, 25%.
  - Split view
  - Parallel recording.

- Recording Quality
  Recording Quality
  
  - Quality: Normal, Super.
  - Codec selection: H.264, HEVC.

- Recording Options
  Recording Options
  
  - Video Time Limit: Off, 1 min, 2 min, 3 min, 5 min, 10 min.
  - Time Lapse Speed: Off, 4x, 12x, 60x, 300x, 900x, 3600x.
  - Pause Function: Off/On.
  - On-Screen Tally Light (OTL): Off/On; adjust size by tapping on OTL when it is shown.
  - Hold to record: Off/On.
  - Auto record: Off/On.
  - Pre-recording: Off, 5, 10, 15, 20, 30 seconds (since FW 261125; not with Auto record or Time lapse).

- Photo Settings
  Photo Settings
  
  - Image Format: JPEG, PNG.
  - Noise reduction: Off/On, demo mode.
  - Freeze on capture: Off/On.
  - Snapshot preview: Off/On, position, freeze seconds: 1-10 seconds.

- Audio Input settings
  Audio Input settings
  
  - Volume of system sounds: 0-100%.
  - Record audio: Off/On.
  - Audio monitor: sound level indicator.
  - Audio sources: wired microphone, line in, USB microphone, HDMI audio.
    System

- Study Info
  Study Info
  
  - Patient Info selection: Off, Human, Veterinarian, Custom (FW 261226+: site-defined fields entered in the form of a "Run in Study" web app; not medical, no DICOM/Worklist/PACS; encrypted on Internal storage).
  - Auto start of Study: Off/On.
  - Worklist search and worklist server setup.
  - Add Patient ID to study folder name: On (default)/Off. While On, a warning shows that Patient ID in folder names is not HIPAA compliant because folder names are not encrypted. Turn Off for HIPAA compliance.

- Device Info
  Device Info
  
  - Institution name
  
  - Department name
  
  - Location
  
  - Device title
  
  - Logo (branding of the recordings)
    Logo (branding of the recordings)
    
    - View, replace, delete.
    - Show logo: Off/On, position, size: 5-40%.

- Printer

- Display
  Display
  
  - Brightness.
  - Pointer Speed (speed of the external pointing device, like a mouse).
  - Display rotation: 0°, 90°, 180°, 270°.
  - Display size: 50-120%.

- Date and Time
  Date and Time
  
  - Time selector.
  - Date selector.
  - Time zone.
  - Date format: YYYY-MM-DD, DD/MM/YYYY, MM/DD/YYYY.

- Language
  Language
  
  - Language of the user interface (except the Settings, which are in English only): English, German, French, Italian, Spanish, Polish, Dutch, Czech, Swedish, Danish, Finnish, Slovak, Norwegian, Russian, Turkish, Brazilian Portuguese, Japanese, Korean, Thai, Chinese Traditional, Chinese Simplified, Arabic.
    Archive

- Storage
  Storage
  
  - Resolution limit: set separately for each Storage type (Internal, USB, Network): 2160p, 1080p, 720p(30), Only images, Off.

- Export
  Export
  
  - Disabled.
  - Export to PACS: PACS server setup, secondary PACS.
  - Export to NAS: NAS server setup.
  - Auto Send: Off/On.
  - Auto Delete: (after Send): Off/On.

- Report Settings
  Report Settings
  
  - Preview
  - Header image selection (hospital logo).
  - Image at the end of the report (signature, stamp).
  - Footer text.
  - Notes before images.
  - Notes text (after images).
  - Page size.
  - Orientation: Portrait, Landscape.
  - Layout: Per page (1–9) or Per row (2–6, default 4 per row).
  - Study info on first page only.
  - Auto reporting: Disabled, Print, PDF, Instant print.
    Advanced

- Connections
  Connections
  
  - Network
    Network
    
    - IP setup: DHCP (Auto) / Static IP selection: IP address, Mask, Gateway, DNS.
    - NTP Server – Network Time Protocol: IP address:port; Test button.
  
  - Network Storage
    Network Storage
    
    - Server Properties: server IP address, folder name, user name, password, label, and domain.
    - Personal mode: When user accounts are enabled and the user is logged in, use this user's name and password to access the Network Storage.
    - Video resolution limit: 2160p, 1080p, 720p, Only Images. These admin limits override the user limit.
    - Find a server.
    - Test.
  
  - Remote Access
    Remote Access
    
    - Remote access: Off/On.
    
    - Use https: Off=HTTP, On=HTTPS.
    
    - Password (for remote access).
    
    - Local storage. Enable local storage on a remote device (MVR Remote App).
    
    - Remote app download QR code.
    
    - WEB streaming. Enable streaming via network and Audio option.
      WEB streaming. Enable streaming via network and Audio option.
      
      - Streaming: Off/On.
      - Always allow (allow watchers to connect without confirmation from operator: Off/On.
      - Enable audio (allow watchers to hear audio from the device): Off/On
      - Stream resolution (maximum, never above the camera's): 2160p, 1080p, 720p (default), 480p.
      - Stream frame rate (maximum, never above the camera's): 60, 30 (default), 15 fps.
      - Stream quality: Normal (default, a quarter of the recording bitrate), Super (the recording bitrate, e.g. remote presentations).
      - Allow record stream (FW 261226+; viewers can record the stream in their browser): Off (default)/On.
      - An amber warning at the top of the screen when recording (two storages with different resolutions, parallel recording) plus the stream or Remote Control may exceed the video encoders (2× 4K60).
    
    - Remote Control (FW 261226+). See, hear and control the recorder's whole screen from a web browser at https://<recorder address>:3334/screen; needs Use https On.
      
      - Remote Control: Off (default)/On.
      - Ask on device (each session must be allowed at the recorder): Off/On (default).
      - Sound (send what the speakers play): Off/On (default).
      - Remote Control resolution (maximum, never above the display's): 1080p, 720p (default), 480p.
      - Remote Control frame rate: 60, 30 (default), 15, 5 fps.
      - Remote Control quality: Normal (default), Super (4 times the bitrate).
      - Allow record remote control (shows the Snapshot and Record buttons in the browser; turned off during a session, it stops and saves a running recording): Off (default)/On.
    
    - API access. Password for the non-blocking API access. Allows simultaneous local use and remote API control.
  
  - External Apps
    External Apps
    
    - Enable External Apps: Off/On.
    
    - Default App selector
    
    - New app: add an external app button (“+”).
    
    - Add/Edit external App
      Add/Edit external App
      
      - Name
      - Description
      - Type: HTTP/HTTPS
      - URL
      - 16:9: Off/On, force this app to display in a 16:9 ratio.
      - Block screen saver: Off/On, screen saver will not be activated when this app is shown.
      - Purpose: Run in Study (FW 261226+, replaces "Run in Live Study"): the app runs with the Study; its study_info.html is the Custom Study Info form and its study_active.html runs as a transparent overlay over the live camera preview (e.g. annotation buttons that inject events into the Study timeline); its study_end.html (FW 261226+) is the findings form opened at Finish Study and by Archive → Edit → Findings, which writes the report body. Not shown as a tile, cannot be the default app; only the first enabled Run in Study app is used.
      - Test, Add, Update.
    
    - List of External Apps with an individual enable button.

- Storage Rules
  Storage Rules
  
  - Disable USB Storage: Off/On.
  - Internal storage cleanup rules: keep 50GB free, keep last 28 days.
  - Auto delete after sending to NAS or PACS.
  - Allow deleting non-empty Studies: Off/On.

- Update & Default
  Update & Default
  
  - Backup settings to USB stick: Save, Restore (Merge or Replace). The `.mvrbackup` file holds settings, Activation Keys, report images, custom AI models and uploaded web apps; restored on another device, that device keeps its Activation Keys, IP address, hostname, name, location and DICOM AE titles (FW 261226+).
  - Format USB Storage.
  - Format Internal Storage.
  - Reset settings to default.
  - Reset device to factory default.
  - Update firmware.

- User accounts
  User accounts
  
  - User accounts enabled: Off/On.
  
  - Add user: “+”.
  
  - LDAP:
    LDAP:
    
    - Enabled: Off/On
    - LDAP Server IP address, server port, Auth path, Naming context, Admin groups, User groups, Guest groups, Caching time (hours), Use SSL: Off/On.
    - Test server connection
    - Test user authentication.
  
  - List of users; allows Role selection: ADMIN, USER, GUEST.

- Security
  Security
  
  - Renew password (time settings).
  - Inactivity time-out: 1-60 minutes or never.

- Activation keys
  Activation keys
  
  - List of active features
  - Enter new key.

- Audit Trail
  Audit Trail
  
  - List of the last 100 events
  - Filter events.
  - Export audit log to USB or to a syslog server / SIEM (UDP, TCP or TLS).
  - Erase audit log.
