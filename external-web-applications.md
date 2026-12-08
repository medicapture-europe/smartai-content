# **External Web Applications**

## **Overview**

The External Apps feature for MVR/MTR recorders and MSP smart panels allows users to access and control smart devices on the local network or launch web tools directly through the recorder's built-in web browser. An external app acts as a shortcut (URL) pointing to either an **external website / web application** or an **internally hosted web application**.

## **Target Devices & Medical Use Cases**

Designed for medical environments, this feature provides direct control over local network devices and surgical utilities, including:

* Video switch matrices  
* Intelligent camera controllers  
* Surgical light controllers  
* Web-based help portals and guidance systems  
* Custom medical utilities and AI visualization tools

### **Empowering Custom Medical Workflows**

While off-the-shelf software cannot address every specialized surgical or hospital requirement, MediCapture empowers users, healthcare facilities, and integration partners to quickly create tailored web applications for their exact clinical needs. Leveraging modern AI coding agents, custom web apps and control interfaces can be developed in as little as 15 minutes—from initial specification to first test deployment on a Class I medical device.

## **Navigation & Configuration**

**Navigation Path:** Settings ➤ Advanced Settings ➤ Connections ➤ External apps

To activate the feature, toggle the **Enabled** slider on the settings screen.

### **Adding Applications**

* **Internally Hosted Web App (+ button):** Tap the **\+** icon to add a new internally hosted app by uploading its .zip package.  
* **External Web App (Link button):** Tap the **Link** icon to add an external web app or website by providing its URL (HTTP or HTTPS address and port).

### **App Metadata & Auto-Discovery**

When creating or editing an app:

* **Custom Name & Description:** Can be specified for each entry.  
* **Favicon:** Discovered and assigned automatically by the system.

## **Per-App Advanced Settings**

Each application includes configurable options:

* **Block Screensaver:** Prevents the device screensaver from activating while the application is active.  
* **Purpose: Run in Study** (FW 261208+, replaces the earlier **Run in Live Study** option): the app runs with the Study. Its `study_info.html` page is the **custom Study Info** form (Start / Edit, with **Settings → System → Study Info: Custom**), and its `study_active.html` page runs as a transparent overlay over the live camera preview for the whole Study, e.g. annotation buttons that inject events into the Study timeline, custom info, aiScope inference visualizations or telemetry overlays. A Run in Study app is not shown as a tile and cannot be a default app; only the first enabled one is used. See *Web Apps in Study* below.  
* **Fix 16:9 Canvas:** Enforces a fixed 16:9 aspect ratio canvas when the app is displayed in the Upper or Lower split-screen view. When a web app runs in portrait mode within an enforced 16:9 canvas, the space beneath the 16:9 area displays External App cards to quickly launch another application.  
* **Default Home App:** Up to two applications can be designated as default home apps to launch automatically upon startup and user login—one assigned to the upper screen half and another assigned to the lower screen half.

## **Web Apps in Study ("Run in Study")**

Available from **FW 261208**. Replaces the earlier **Run in Live Study** option.

### Summary

A site can deliver its own study workflow as **one web app**: a single `.zip` installed on the device as an External app with the purpose **Run in Study**. The app runs with the study and can contain two pages, each optional:

| Page | Opens | Used for |
|---|---|---|
| `study_info.html` | on **Start** and on **Edit**, when Study Info is **Custom** | a form for the site's own study fields, see *Custom study info* |
| `study_active.html` | for the whole study, over the live camera picture (any study type) | a transparent overlay, e.g. annotation buttons, see *Annotations over the live view* |
| `index.html` | not opened for Run in Study | a description page for a PC browser with links to preview the other two; required in the zip |

For example, a clinical trial gets its intake form (Site ID, Visit, Disease Type) and its procedure annotations (colon segments and their status) in one file. A complete example is MediCapture's `trial_study` sample app.

The pages talk to the device through `window.MvrOverlay`, documented in *MVR web-app JavaScript bridge* (below in this document). Both pages come from the same origin, so they share `localStorage`: the form can leave values for the overlay (the sample adds the visit to each annotation).

#### Applications

**Run in Study** turns the recorder into a configurable study workflow tool. Custom study info and the live overlay can be used together or separately. Examples:

* **Clinical trials:** custom study info (Site ID, Visit, Disease Type, …) instead of patient data, and study annotations recorded in the study timeline next to the videos and images, ready for trial data analysis and dataset collection.
* **Study annotation tool:** overlay buttons that show custom information and inject labeled events into the study timeline at the exact moment of the tap (segments, actions, findings).
* **Research and teaching:** structured, non-patient metadata and time-stamped markers for later review.
* **Industrial inspection:** own fields (Part number, Line, Inspector) instead of medical patient fields.
* **Live visualizations:** aiScope inference results, real-time telemetry or graphic overlays over the camera preview.

### Setup on the device

1. **Install the app.** Copy the `.zip` file to the **root folder** of a USB drive and plug the drive into the device. Then:
   1. Open **Settings → Advanced → Connections → External apps** and turn on **External apps enabled**.
   2. In **New web app**, tap **+** (host internal app) and choose the `.zip` file.
   3. In the app editor, set **Purpose** to **Run in Study**, give the app a name, and save.

   A Run in Study app is not shown as a tile and cannot be the default app. Only the **first** enabled Run in Study app is used: keep one enabled.
2. **For the form, select Custom.** Open **Settings → System → Study Info** and select **Custom**. With Human or Veterinary study info only the overlay runs.
3. **Check it.** Tap **Start** on the Live screen: the form opens (Custom), and after **Save** the overlay shows over the live picture.

To update the app later, copy the new `.zip` to the USB drive, open the app in **External apps** and tap **Upload web**.

When the app has no `study_info.html`, a Custom study starts without custom info (with a warning). When it has no `study_active.html`, there is no overlay.

### Making the app

1. Write the pages (see the two sections below). The easiest way is with an AI coding assistant (an LLM agent such as Claude): attach this document (`external-web-applications.md`, the bridge section) and the matching sample page of the `trial_study` sample app, and describe what you need.
2. Write `index.html`: copy the sample's and change its text.
3. **Try it on a PC:** serve the folder over localhost (for example `python -m http.server 8000` in it) and open `http://localhost:8000/` in Chrome. Without the device the form shows the YAML it would save, and the overlay logs its timeline events to the browser console. Opening the files directly (`file:`) also works for one page, but the browser may then not share saved values between the pages.
4. **Zip it**, with `index.html`, `study_info.html` and/or `study_active.html` at the top of the zip (images or scripts next to them, referenced with relative paths). Install it as described in *Setup on the device*.

Rules for both pages:

- **No internet:** keep everything in the zip. The device may have no internet access.
- **Feature-detect** `window.MvrOverlay`: the pages also run in a PC browser.
- **Avoid `<select>` drop-down lists:** on the device their list of options can open at the wrong place. Use buttons (radio groups) instead, or a drop-down implemented in HTML+JS.

### Custom study info

**Custom** study info lets a site record its own study fields instead of the medical patient fields (**Human** / **Veterinary**). Examples are a clinical trial (Site ID, Visit, Disease Type) or an industrial inspection (Part number, Line, Inspector). The fields are entered in the app's `study_info.html` form. MVR does not need any change for a new set of fields: only the form changes.

Custom study info is **not medical**. It is not used for DICOM, Worklist or PACS, and it is **stored unencrypted**. Do not put patient names, dates of birth or other patient-identifying data into custom fields.

#### What the user sees

- **Start a study:** tapping **Start** opens the form. The user fills it in and taps **Save**, and the study starts. Tapping **X** in the form header cancels, and no study is started.
- **Edit:** **Edit** on the Info screen or on an Archive study opens the same form with the current values. Saving updates the study.
- **Info, Archive and Report:** the fields are shown as `Name: value` rows, in the order the form sends them. Archive cards show a short summary.
- **Search:** Archive search finds studies by any custom field value. For example, `crohn` finds `Crohn's Disease`.
- **No form:** if External apps are off, no enabled **Run in Study** app exists, or the app has no `study_info.html`, Start shows a warning and the study starts without custom info. Study Info settings also warn when there is no Run in Study app.

#### Differences from Human / Veterinary

| | Human / Veterinary | Custom |
|---|---|---|
| Fields | fixed patient fields | any fields defined by the form |
| Entry | built-in form | site-supplied web form |
| DICOM Worklist | available | hidden |
| Patient ID in study folder name | optional | not available |
| Study text burned into video and images | yes | no (date/time stamp still follows its own setting) |
| PACS export, Copy as DCM | available | not available; studies are copied without DCM conversion |
| NAS export, USB copy | available | available |
| Study info file | `study_info.yaml`, encrypted on Internal storage | `study_info.yaml`, **unencrypted** |
| Remote App | as before | view and search only, no edit |

If PACS export is already configured when Custom is selected, it stays configured but shows a warning, and studies with custom info are not sent.

#### Making the form

The form is an ordinary web page, `study_info.html`, using `getStudyInfoYaml()` / `submitStudyInfoYaml()` (see *Study Info input* in the bridge section below). The example is `study_info.html` of the `trial_study` sample app. For an AI assistant, attach this document (`external-web-applications.md`, the bridge section) and that example, and adapt this prompt:

```text
Write a single self-contained study_info.html: the study info form of a "Run in Study" web app
for an MVR medical video recorder. Use window.MvrOverlay as documented in the attached
MVR_webapp_bridge.md (getStudyInfoYaml / submitStudyInfoYaml). Follow the attached
study_info.html as the example.

Fields (the name is used as the YAML key and shown to users as is):
1. "Site ID" - site number from the trial protocol; text, required.
2. "Visit" - trial timeframe; one of: Beginning, 10th week, 20th week, 30th week,
   40th week, 52nd week.
3. "Disease Type" - one of: Crohn's Disease, Ulcerative Colitis.
4. "Open Forceps Size (mm)" - number with one decimal, used as a size reference on video.

Requirements:
- Dark theme, large text for a 1920x1080 touch screen; accent color #42a8d8.
- Choices as rows of buttons (radio groups), or a drop-down implemented in HTML+JS for long lists;
  never native <select> drop-down lists.
- Number fields without spinner buttons.
- Edit: prefill from getStudyInfoYaml(). New study: prefill with the last saved values
  (localStorage, under a key unique to this form).
- Enter saves only on the Save button; arrow keys move within a button group.
- Without window.MvrOverlay (a PC browser), show the resulting YAML instead of saving.
```

Rules for the form:

- **Field names** are shown to users as they are, so write them as users should read them (`Site ID`, not `site_id`).
- **Values** are saved as text. A number like `5.0` is shown as `5.0`.
- **`Type`, `StudyDate` and `Creator`** are set by the device. The form cannot set them.

### Annotations over the live view

`study_active.html` runs as a **transparent overlay** over the live camera picture for the whole study, with any study type. A typical use is **annotating the study in real time**: tapping on-screen buttons records events in the study **timeline** (`timeline.ndjson` in the study folder) while the study runs, next to MVR's own events (captures, recordings, signal changes).

#### Using the sample overlay

The sample `study_active.html` of the `trial_study` sample app shows colonoscopy segments with a status submenu:

- **Annotate:** tap a segment (`Illeum`, `R.Colon`, … `Rectum`) to select it: white text turns into enlarged yellow. One segment is selected at a time. Selecting opens the **Status** buttons (`Landmarked`, `Inaccessible`, `Not Explored`, `Fully Resected`, `Partially Resected`); tap one to record it. Tap the selected segment again to finish it.
- **Move / resize:** drag anywhere on the buttons to move them; pinch with two fingers (or use the mouse wheel) to resize. The position and size are remembered on the device.
- **Recording warning:** tapping a button while the device is not recording shows a banner ("Recording is not active…"); **Dismiss** hides it until the next session.
- Taps outside the buttons go through to MVR's own controls underneath.

The buttons are set in the `MENU` block at the top of the page: edit it to match your own procedure.

#### Timeline events

Each tap records one `"ext"` event; MVR adds `ts`, `ev` and `ip`:

```json
{"ts":1796476800000,"ev":"ext","ip":"localhost","marker":"R.Colon","visit":"20th week"}
{"ts":1796476805000,"ev":"ext","ip":"localhost","marker":"R.Colon","modifier":"Landmarked","visit":"20th week"}
{"ts":1796476950000,"ev":"ext","ip":"localhost","marker":"R.Colon","status":"finish","visit":"20th week"}
```

`visit` comes from the form of the same study and is left out when there is none (e.g. a medical study).

#### Rules for the overlay

- **Transparent:** `html, body { background: transparent; }`, and no full-screen opaque elements, or the camera picture is hidden.
- **Claim your taps:** call `window.MvrOverlay.reportInteractive()` on `pointerdown` on your own controls; other taps pass through to MVR's controls.
- **Events:** `injectTimelineEvent(JSON.stringify({...}))` returns `false` when there is no active study. `isRecordingActive()` tells whether the device records.
- Keep the controls small and movable: the live picture is what the user watches.

### Troubleshooting

| Symptom | Check |
|---|---|
| Start or Edit shows "Custom study info unavailable: no enabled "Run in Study" web app with study_info.html" | External apps enabled is on; the app is enabled, its Purpose is **Run in Study**, and `study_info.html` (exactly this name) is in the zip. Only the **first** enabled Run in Study app is used. |
| No overlay during the study | `study_active.html` (exactly this name) is in the zip; the app is the first enabled Run in Study app. |
| The camera picture is hidden during the study | `study_active.html` is not transparent: set `html, body { background: transparent; }`. |
| MVR's buttons don't react under the overlay | The overlay calls `reportInteractive()` too broadly (e.g. on `body`): call it only on its own controls. |
| "Invalid study info: expected a YAML map" when saving | The form sends malformed YAML. Open `study_info.html` on a PC, save, and check the YAML it shows. |
| Upload fails with "No index.html in zip" | `index.html` must be at the top of the zip, or inside one single folder. |
| Studies are not sent to PACS / no DCM files | Expected for custom studies; use NAS export or USB copy. |
| Fields are not shown on a study | The study was started without the form (warning case above). Use **Edit** to add the info. |

## **Custom Web App Packaging & Upload Rules**

For internally hosted web applications:

1. Package the web application files into a .zip archive.  
2. Ensure the main entry point is named index.html and is located in the **root directory** of the zip archive (not inside any subfolder).  
3. Copy the .zip file to a USB drive and connect it to the recorder device.  
4. Select the app on the settings screen, tap **Upload web**, and select the .zip file from the USB drive.

### **Pre-loaded and Internally Hosted Web Apps**

* **URL Endpoints & Port Allocation:**  
  * Pre-loaded internal apps run locally at http://localhost:3335/1, http://localhost:3335/2, up to slot 99\.  
  * User-uploaded apps are served at http://localhost:3335/100 and above.  
* **Persistence & Updates:** Pre-loaded internal apps **cannot be deleted**, but their content can be updated at any time by re-uploading a new .zip archive.

## **List Management**

* **Rearranging Apps:** Tap the arrow buttons to reorder how app shortcuts appear on the Start screen.  
* **Edit & Delete:** Any custom app can be edited or deleted. (Pre-loaded apps are locked against deletion).

## **User Interface & System Behavior**

### **Navigation & Window Behavior**

* **Start Screen Shortcuts:** App icons appear in a horizontal bar of app cards on the Start screen and in the lower screen half. Tapping an app card launches the app in the respective upper or lower screen half.  
* **Background Execution:** Web apps behave like tabs in a regular browser. Closing the browser window by tapping the **"X"** button in the top-left corner of the header keeps the browsing progress running in the background, allowing you to resume from the exact same point when reopening the app. Background activity remains active until the user logs out or restarts the device.

### **Header Controls & Floating Action Button (FAB)**

* **Header Visibility:** When opened, the browser window initially hides the header navigation bar. Tap the **Floating Action Button (FAB)** to reveal the navigation bar.  
* **FAB Dragging & Positioning:** The FAB can be dragged to a less obstructive location on screen or docked along the upper edge of the view to minimize its footprint. In 16:9 mode, the FAB can also stick directly beneath the view window.  
* **Navigation & Audio Controls:**  
  * **Reload:** Tap the **Reload** icon on the right side of the screen header (next to the app icon) to refresh current web page content.  
  * **Back:** Tap the **\<** button in the right corner of the header to navigate back to the previous page.  
  * **Sound Controls:** The header automatically provides audio controls when the active web app uses sound.

## **Designing Web Apps for MVR/MTR/MSP Devices**

When developing custom web applications for MVR, MTR, or MSP devices, follow these core development rules and leverage built-in integration capabilities:

### **Core Rules**

* **Standard Web Architecture:** Build the application as a standard website or web application using standard HTML, CSS, and JavaScript.  
* **No External Dependencies:** Ensure all scripts, stylesheets, fonts, and media assets are contained locally within the uploaded package and referenced relatively. Do not rely on external CDN links or online libraries, as local network setups may lack internet access.

### **Integration Possibilities for Web App Designers**

* **Device Awareness & Licensing (window.MvrOverlay):** Custom web apps can detect whether they are running inside an MVR device, read hardware model and firmware information, and check active feature licenses (e.g., AI Scope, PACS/DICOM, 4K).  
* **Live Study & Recording State Feeds (SSE):** Real-time Server-Sent Event (SSE) streams (/study/events) push live recording state changes (start, pause, resume, stop), snapshot triggers, and camera signal updates directly to the web app without polling.  
* **Real-Time Vision-AI Data Stream:** The /ai/events feed delivers continuous live inference results directly from the built-in aiScope vision AI inference engine to the web app for displaying live graphic overlays or diagnostic indicators.  
* **Custom Medical Timeline Logging:** Web apps can write custom events, markers, and notes into the active medical study's timeline (timeline.ndjson) using native bridge methods (injectTimelineEvent).  
* **Custom Study Info (FW 261208+):** A Run in Study app's `study_info.html` form reads and submits custom study fields (getStudyInfoYaml() / submitStudyInfoYaml()) when Study Info is set to Custom.  
* **Interactive Touch Gesture Control:** When running as a transparent overlay over active camera views (`study_active.html` of a Run in Study app), web apps can use native gesture reporting (reportInteractive()) to intercept touch inputs while letting underlying native controls remain accessible.

# MVR web-app JavaScript bridge (`window.MvrOverlay`)

When an external web app is opened inside the MVR device (either in the normal
side-by-side pane or as a **"Run in Study"** app, see below),
MVR injects a JavaScript bridge object into the page as `window.MvrOverlay`.

This lets a web page:

- **detect that it is running inside an MVR device** (rather than in an ordinary
  desktop/mobile browser), and
- read basic, non-sensitive **device identity** (device ID, hardware model, app
  and firmware version), and
- check whether a **paid feature** is activated on the device, and
- read the current active **study path**, and
- read the current **recording status**, and
- (overlay mode only) opt a touch gesture out of native click-through, and
- (study info form only) read and submit **custom study info**.

The bridge is attached to every external web app configured on the device, over
both `LOCAL` and `HTTP(S)` schemes. On any other browser the object simply does
not exist.

> Availability note: the bridge is a native
> [`@JavascriptInterface`](https://developer.android.com/reference/android/webkit/JavascriptInterface)
> object. All methods are synchronous and return primitive values (strings /
> numbers / booleans / null). Only methods annotated for JavaScript are
> callable; nothing else on the object is accessible.

---

## "Run in Study" apps: one app, two pages

A web app whose **Purpose** is **Run in Study** (Settings → Advanced →
Connections → External apps; External apps must be enabled) runs with the
study. It is one app, e.g. one `LOCAL` zip, with up to two pages next to its
`index.html`:

| Page | Opens | Role |
|---|---|---|
| `study_info.html` | on **Start** and on **Edit**, with Study Info set to **Custom** | custom study info form, see *Study Info input* below |
| `study_active.html` | for the whole study, over the live camera preview (any study type) | transparent overlay, see *Active-study overlay* below |
| `index.html` | not opened for Run in Study | description page for a PC browser, with links to the two pages to preview them; required in an uploaded zip |

- Each page is optional. When MVR gets **404 Not Found** for a page, that role
  is skipped: without `study_info.html` a study starts with empty custom info
  (as if there were no app), without `study_active.html` there is no overlay.
- **`study_active.html` must be transparent**, or it hides the camera preview:
  `html, body { background: transparent; }`, and no full-screen opaque elements.
- Pages are also opened in a PC browser for preview: always feature-detect
  `window.MvrOverlay`.
- Both pages come from the same origin, so they share `localStorage`: the form
  can leave values (e.g. the visit) for the overlay to use.
- For an `HTTP`/`HTTPS` app the pages are next to its URL: for
  `https://host/trial/` (or `https://host/trial/index.html`) they are
  `https://host/trial/study_info.html` and `https://host/trial/study_active.html`.
- Only the first enabled Run in Study app is used.

A complete example is MediCapture's `trial_study` sample app:
a clinical trial intake form and annotation buttons over the live view that
record timeline events. Zip the folder's files and upload them as a `LOCAL` web
app.

---

## Detecting the MVR device

Feature-detect the bridge before using it. Its presence is itself the signal
that the page runs inside MVR:

```js
const onMvr = !!(window.MvrOverlay && window.MvrOverlay.getDeviceId);

if (onMvr) {
    // running inside an MVR device
} else {
    // running on an external PC / plain browser
}
```

---

## Device identity

### `window.MvrOverlay.getDeviceInfo() → string (JSON)`

Returns all device identity fields as a JSON string. Parse it with
`JSON.parse`. The `firmware` key is omitted when the firmware version is not
available on the device.

```js
const info = JSON.parse(window.MvrOverlay.getDeviceInfo());
// {
//   "deviceId":   "A1B2C3D4",   // device serial / ID (hex string)
//   "model":      "MVR-PRO",    // hardware model name (upper case)
//   "appVersion": 260704,       // app version code, integer (see note below)
//   "firmware":   "1.2.3"       // firmware version string (key omitted if unknown)
// }
```

The `deviceId` is the same value shown on the device **INFORMATION** screen
(field **ID**) and printed on the unit's label, so it is safe to display or log
in the web app.

### Individual getters

The same values are also available one at a time:

| Method | Returns | Notes |
| --- | --- | --- |
| `getDeviceId()` | `string` | Device serial / ID, hex string. Same as INFORMATION-screen **ID**. |
| `getModelName()` | `string` | Hardware model name, upper case. Same as INFORMATION-screen **HW**. |
| `getAppVersion()` | `number` | App version code, integer. See note below. |
| `getFirmwareVersion()` | `string \| null` | Firmware version, or `null` if unavailable. |

```js
const id    = window.MvrOverlay.getDeviceId();
const model = window.MvrOverlay.getModelName();
const app   = window.MvrOverlay.getAppVersion();       // e.g. 260704
const fw    = window.MvrOverlay.getFirmwareVersion();  // may be null
```

> **App version format.** The value is derived from the build date. It is the
> lower 6 digits of a `yyyyMMdd` build stamp (i.e. `yyMMdd`) — for a build made
> on 2026-07-04 the value is `260704`. Larger numbers indicate newer builds, so
> a numeric comparison is a reliable "newer than" check within the same century.

---

## Paid features

### `window.MvrOverlay.hasFeature(id) → boolean`

Returns `true` when the paid feature `id` is activated on this device. Feature
IDs are stable strings:

| Feature ID | Feature |
| --- | --- |
| `mvr_pro_4k` | 4K recording |
| `mvr_pro_pacs` | DICOM / PACS |
| `mvr_435_activation` | MVR unlock (the `435` in the name is historical) |
| `mvx_441_activation` | MVX441 |
| `mvr_aiscope` | AI Scope |

```js
if (window.MvrOverlay?.hasFeature?.('mvr_aiscope')) {
    // AI-Scope UI
}
```

Notes:

- Only the on/off state is exposed. The activation keys themselves are **not**
  readable from a web app.
- An unknown feature ID returns `false`.

---

## Active study

### `window.MvrOverlay.getCurrentStudyPath() -> string | null`

Returns the current active study folder path, or `null` when there is no active
study.

```js
const studyPath = window.MvrOverlay?.getCurrentStudyPath?.() ?? null;

if (studyPath) {
    // e.g. "CASE0001" or another MVR study folder path
}
```

Notes:

- The value is the study path used by MVR for the active study folder.
- This method is read-only. It does not create, start, finish, or change a
  study.

---

## Recording status

### `window.MvrOverlay.isRecordingActive() -> boolean`

Returns `true` when the main video recorder is currently active. A paused
recording is still considered active because recording has been started and the
current recording file/session has not been stopped yet.

```js
const recordingActive = window.MvrOverlay?.isRecordingActive?.() === true;
```

### `window.MvrOverlay.getRecordingState() -> string`

Returns the exact main recording state:

- `"STOPPED"` — no main recording is active.
- `"RUNNING"` — main recording is actively writing video.
- `"PAUSED"` — main recording is started but currently paused.

```js
const state = window.MvrOverlay?.getRecordingState?.() ?? "STOPPED";

if (state === "RUNNING" || state === "PAUSED") {
    // recording is active
}
```

Notes:

- These methods are read-only. They do not start, stop, pause, or resume
  recording.
- The status is the current in-device state at the moment the method is called;
  call it again when you need a fresh value.

---

## Study timeline: inject a custom event

During an active study MVR keeps a **timeline** of events (study start/finish,
snapshots, recordings, signal changes, …) as a `timeline.ndjson` file inside the
study folder. A web app can add its own **external** events to that timeline.

### `window.MvrOverlay.injectTimelineEvent(json) → boolean`

Records one custom event into the current study's timeline. The argument is a
**JSON object string**; its fields are stored alongside the event. The record is
written as an `"ext"` event with `"ip":"localhost"` and an `"ts"` timestamp
(epoch milliseconds) added by MVR:

```js
const ok = window.MvrOverlay?.injectTimelineEvent(
    JSON.stringify({ marker: "incision", note: "step 1" })
);
// -> resulting timeline line:
// {"ts":1751731200000,"ev":"ext","ip":"localhost","marker":"incision","note":"step 1"}
```

Returns:

- `true` — the event was accepted for recording.
- `false` — there is **no active study** (or it is already finished), or the
  argument is not a valid JSON object.

Notes:

- The study folder is created lazily. Injecting an event **triggers folder
  creation** (like a capture/recording does): the first event on its own is
  enough to materialize the study folder and its `timeline.ndjson` on disk.
- The reserved keys `ts`, `ev` and `ip` are always set by MVR and cannot be
  overridden by the supplied JSON.
- The call is best-effort and returns immediately; the actual disk write happens
  asynchronously.

---

## Active-study overlay: touch pass-through

Only relevant in the overlay, the `study_active.html` page of a **Run in Study**
app (transparent layer on top of the live camera preview, with native controls
still tappable underneath).

### `window.MvrOverlay.reportInteractive() → void`

By default a touch on the transparent overlay passes **through** to the native
control underneath. Call `reportInteractive()` from a page gesture handler to
claim that gesture for the web page instead, so the tap is **not** forwarded to
native controls.

```js
element.addEventListener('pointerdown', () => {
    // this tap is for the web UI, not for the native control behind it
    window.MvrOverlay?.reportInteractive();
});
```

Notes:

- The overlay's own chrome (FAB / toolbar) always blocks pass-through; you only
  need `reportInteractive()` for your page's own interactive content.
- The overlay and AOI (area-of-interest) editing are mutually exclusive, since
  AOI's drag handles can't receive touch through the overlay.
- Calling `reportInteractive()` outside overlay mode is harmless (no effect).

---

## Study Info input: custom (non-medical) study info

For studies whose metadata doesn't fit the medical patient form (clinical
trials, research, industrial use), **Study Info** can be set to **Custom**
(Settings → Study Info). The study info is then entered in the `study_info.html`
page of your **Run in Study** app (see above):

1. Tapping **Start** opens `study_info.html` with a pinned header. The **X**
   button cancels: no study is started or changed.
2. The same form opens for **Edit** of a custom study on the Info and Archive
   screens.

Without such an app or page, a study starts with empty custom info.

The fields are stored, unencrypted, in `study_info.yaml` in the study folder.
They are shown as `Key: Value` lines on the Info, Archive and Report screens, and
Archive search matches them. Custom studies are never sent to PACS or converted
to DICOM, have no text on video stamps and no ID in folder names; NAS export works.

These methods are active **only** in the form (`study_info.html` opened from
Start or Edit). In any other page, the overlay included, `getStudyInfoYaml()` returns `null` and
`submitStudyInfoYaml()` returns `false`.

### `window.MvrOverlay.getStudyInfoYaml() -> string | null`

When editing: the study's current `study_info.yaml` as-is (`null` if it has
none). For a new study: `null`.

### `window.MvrOverlay.submitStudyInfoYaml(yaml) -> boolean`

Submits the study info as a YAML map (`key: value` lines).

- `false`: not a valid YAML map; MVR shows an error and the form stays open.
- `true`: accepted; MVR closes the form and starts the study (new) or saves
  the info (edit).

MVR always sets the keys `Type` (`CUSTOM`), `StudyDate` and `Creator`; values
of these keys in the submitted YAML are ignored. Other keys keep their order.
Values are stored as text: quote keys and string values (`"Site ID": "SITE-042"`).

```js
const yaml = Object.entries(fields)
    .map(([k, v]) => `${JSON.stringify(k)}: ${JSON.stringify(String(v))}`)
    .join("\n");
if (!window.MvrOverlay.submitStudyInfoYaml(yaml)) {
    // invalid YAML: MVR showed an error, the form stays open
}
```

Resulting `study_info.yaml`:

```yaml
Type: "CUSTOM"
StudyDate: 1796476800000
Creator: "clinician"
"Site ID": "SITE-042"
Visit: "20th week"
"Disease Type": "Crohn's Disease"
"Open Forceps Size (mm)": "5.0"
```

A complete example form (clinical trial intake) is
`study_info.html` of the `trial_study` sample app.

---

## Compatibility

- Always feature-detect (`window.MvrOverlay?.method`) — the object is absent in
  ordinary browsers and on MVR firmware predating this bridge.
- The bridge is read-only except `injectTimelineEvent()` (adds a timeline event)
  and `submitStudyInfoYaml()` (study info form only).
- Avoid native `<select>` drop-down lists. In the MVR WebView (seen on
  Android 12, WebView 158) the list of options sometimes opens at the top left
  of the page at full width, briefly or until closed. When the list is moved
  through with the arrow keys, the current row isn't highlighted. Both happen
  inside the WebView, so MVR can't fix them. Use radio buttons styled as buttons
  instead (they also need one tap less), or a drop-down implemented in HTML+JS. The
  sample form shows the radio-button approach.

---

# MVR HomeWeb API (live study, AI, and device data)

The **HomeWeb** server hosts the self-hosted web apps of the device. Each one has
a slot and lives in its own sub-folder: `homeweb_<slot>.zip` in the iMave folder,
served at `http://<device>:3335/<slot>/` (slots 1–99 ship with the firmware,
100+ are uploaded by the user). In addition to serving static files it exposes
**Server-Sent Events (SSE)** endpoints that push live device events to the
browser as they happen — no polling required.

Reference your assets **relatively** (`href="styles.css"`), so the page works
under its sub-folder. A bundle that references them from the root
(`/assets/x.js`, the Vite/React default) still loads — the server falls back to
the `Referer` to find the app — but relative paths avoid relying on that.

Two independent SSE feeds exist:

| Feed | SSE endpoint | Poll fallback | Payload |
|------|--------------|---------------|---------|
| **Study / recording** | `GET /study/events` | `GET /study/latest` | one timeline event per message |
| **Vision-AI** | `GET /ai/events` | `GET /ai/latest` | one inference result per message |

Both are **unidirectional** (device → browser). The browser cannot push back
over these; to *write* an event into the study timeline from the page, use
`window.MvrOverlay.injectTimelineEvent(...)` (see
[`MVR_webapp_bridge.md`](MVR_webapp_bridge.md)). Device identity and paid-feature
activation are not served here either — they are read from the same bridge
(`getDeviceInfo()`, `hasFeature(id)`), which is not reachable from an ordinary
browser on the network.

> This document covers the **HomeWeb browser app** only. The transparent
> "Run in Study" **overlay** WebView (`study_active.html`) uses the separate, pull-only
> `window.MvrOverlay` bridge and does **not** receive these SSE feeds.

---

## Study / recording feed — `/study/events`

This is the feed to use for notifications about **snapshot**, **recording
start/stop**, and **recording pause/resume**, plus study lifecycle and signal
changes. It mirrors, line for line, exactly what the device records to the
study's `timeline.ndjson` — so the browser sees the same authoritative event
stream the device persists to disk.

### Event schema

Each SSE message's `data` is a single JSON object. Every object has:

- `ts` — event time, epoch milliseconds (number)
- `ev` — event name (string)

plus event-specific fields:

| `ev` | Meaning | Extra fields |
|------|---------|--------------|
| `study_start`  | A study session began | `folder_name`, `device_id` |
| `study_finish` | The study session ended | — |
| `rec_start`    | Recording started | `file_name` |
| `rec_pause`    | Recording paused | `file_name` |
| `rec_resume`   | Recording resumed | `file_name` |
| `rec_stop`     | Recording stopped | `file_name` |
| `rec_error`    | Recorder error | `file_name` |
| `snapshot`     | A snapshot/photo was saved | `file_name` |
| `signal_good`  | A camera input got signal | `input_name`, `signal_resolution` |
| `signal_lost`  | A camera input lost signal | `input_name` |
| `signal_change`| Input mode / view layout changed | `mode`, `inputs` (array) |
| `ext`          | External event injected via API or `injectTimelineEvent` | `ip`, plus caller fields |

> The `snapshot`, `rec_*`, `signal_*` set may grow — treat an unknown `ev` as a
> pass-through and switch only on the names you care about.

### Example

```js
const es = new EventSource('/study/events');

es.addEventListener('message', (e) => {
    const ev = JSON.parse(e.data);
    switch (ev.ev) {
        case 'rec_start':  onRecordingStarted(ev.file_name); break;
        case 'rec_stop':   onRecordingStopped(ev.file_name); break;
        case 'rec_pause':  onRecordingPaused(); break;
        case 'rec_resume': onRecordingResumed(); break;
        case 'snapshot':   onSnapshot(ev.file_name); break;
        // study_start / study_finish / signal_* / ext ...
    }
});
```

### Rebuilding current state on connect

When a browser connects **mid-study**, the server immediately replays the most
recent buffered events (up to a few hundred) so the page can reconstruct the
current recording/signal state — you do not have to wait for the next live
event. Fold over the replayed events on load to compute "am I recording right
now?" rather than assuming a clean start.

If you only need a single most-recent value (e.g. a lightweight poll from a page
that can't hold an SSE connection open), `GET /study/latest` returns the last
event object as JSON (or `{}` if none yet).

---

## Vision-AI feed — `/ai/events`

Real-time vision-AI inference results, one JSON object per message, forwarded
verbatim from the on-device native inference process. This is a **latest-only**
feed: a freshly connected browser receives the most recent result immediately,
and there is no history replay. `GET /ai/latest` is the poll fallback.

```js
const es = new EventSource('/ai/events');
es.onmessage = (e) => render(JSON.parse(e.data));
```

---

## Reconnection & delivery semantics (both feeds)

- **Auto-reconnect.** `EventSource` reconnects automatically if the connection
  drops; the server advertises a 3 s retry hint.
- **No duplicates across reconnect.** Every frame carries an SSE `id:`. On
  reconnect the browser automatically sends the last id back via the
  `Last-Event-ID` header, and the server resumes from the next event — you will
  not re-receive events you already processed. (This resume works within the
  server's replay window; after a very long disconnect, older buffered events
  may have aged out.)
- **Keep-alive.** A `: ping` comment line is sent every 15 s so idle connections
  and dead sockets are detected promptly. `EventSource` ignores comment lines;
  you never see them as messages.
- **Back-pressure.** Each client has a bounded per-connection queue; if a browser
  falls badly behind, the oldest queued frames are dropped rather than stalling
  the device. A slow page can therefore miss intermediate events — reconcile
  against state, don't assume every single frame is delivered under overload.
- **Overload.** The AI feed is latest-only by design, so drops there just mean
  "you got a newer frame instead."

---

## Availability / lifecycle notes

- The HomeWeb server (and therefore these endpoints) runs **only** when a
  `LOCAL`-type external web app is configured/enabled on the device. When it is
  off, the endpoints are unreachable.
- The server is **not** tied to a single study — it stays up across studies while
  the home app is enabled. One SSE connection therefore spans multiple studies:
  it delivers `study_finish` for one study and later `study_start` for the next
  over the same stream. **Reset your per-study UI state on `study_start`** (and
  keep in mind the replay buffer on connect may include the tail of a just-ended
  study). A connection actually closing means the home app was disabled or the
  device restarted — treat that as "reconnect", which `EventSource` does for you.
- Both feeds share the same origin/port as the served web app (`:3335`) and live
  at the server root, shared by every hosted app, so
  `new EventSource('/study/events')` just works from any hosted page. A path
  relative to the app's own sub-folder (`new EventSource('study/events')`, which
  resolves to `/<slot>/study/events`) is served as well.

---
