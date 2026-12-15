# Reporting and Automation Reporting

Applicable to all MediCapture **MVR** and **MTR** medical video recorders.
Firmware version: **261207 or newer**.
*Note: Older firmware versions (FW 250924+) support basic Automation Reporting, but may lack newer options such as images-per-row layouts, notes before images, "Study info on first page only", and Instant print.*

A report is a printable document (**PDF** or **paper**) of a study containing the study information (for **Custom** study info, FW 261208+: the custom fields as `Name: value` rows), the study's findings (FW 261214+, from a **Run in Study** web app), selected images with their notes and annotations, custom report notes, a signature/stamp image, and a footer. Reports can be created manually on the **Report** screen, or automatically via **Auto reporting** (at the end of a study, or page-by-page during the study with **Instant print**).

---

## 1. Report Description and Structure

Every generated report can include the following elements:

1. **Report Header Image** (first page only) — e.g., institution logo. Shown whole (never cropped) and takes at most half of the first page.
2. **Institution Name and Location** (configured under **Settings > System > Patient info**).
3. **Device Name, Model, Device ID, and Firmware Version** of the recorder used to create the report.
4. **Patient Last and First Name**.
5. **Patient ID Number**.
6. **Patient Gender**.
7. **Patient Birth Date**.
8. **Performing Physician**.
9. **Study / Series Description**.
10. **Case Folder Name** (unique name constructed from the timestamp and Device ID).
11. **Report Creation Date**.
12. **Current / Total Number of Report Pages**.
13. **Notes before images** — custom Markdown text placed on the first page between the study information and the images.
14. **Image File Name**.
15. **Image Captured Date**.
16. **Image Notes** — added in **Review → Notes** (up to 4 lines shown; longer notes are shortened).
17. **Image Annotations** — annotations applied to the image in Image Review.
18. **Report Notes (after images)** — ending notes (e.g., findings or diagnosis), written in Markdown.
19. **Image at the end of report** — institution stamp or physician signature placed after the ending notes.
20. **Footer Text** — Markdown text placed at the bottom left of every page.
21. **Findings** (FW 261214+, only with a **Run in Study** web app) — the report body written by the app's findings form, placed on the first page after the study information and before *Notes before images*. See [Findings](#findings-from-a-run-in-study-web-app).

### How Pages Are Laid Out

- **First page:** Header image, full study/header information (items 2–12), **Findings** (if any), **Notes before images**, then images.
- **Following pages:**
  - When **Study info on first page only** is **Off**: the full header table (items 2–12) repeats on every page to ensure traceability and prevent pages from being mixed up.
  - When **Study info on first page only** is **On**: pages 2 and later show a single summary line (study, patient, ID, date, page number) instead of repeating the full study information.
- **Last page:** Remaining images, **Notes after images**, then the signature/stamp image.
- **Every page:** Footer text at the bottom left.
- Long notes continue onto the next page automatically.
- If the notes after the images need room, the last row of images may be slightly smaller so that the notes can follow on the same page.
- The **PDF**, **printout**, and **preview** always have the exact same page layout and breaks.

### Findings from a Run in Study Web App

Available from **FW 261214**. A site's own **Run in Study** web app can provide a findings form (`study_end.html`) for any study type. The form opens at **Finish study**, and its text becomes the **body of the report**: for example a report title, the procedure, the results, statistics and the annotations made during the study.

- **Position:** page 1, after the study information and before *Notes before images*. With **Instant print**, page 1 is printed before the findings exist, so they come at the end of the report, before *Notes after images*.
- **Modes:** *Only images* leaves the findings out. *Anonymize* shows them **unchanged**, so the findings must not contain patient names, IDs or birth dates.
- **Formatting:** headings, paragraphs, bold, italic, bullet and numbered lists, horizontal rules. Tables are not drawn as tables and images are not shown.
- **Add or change later:** in **Archive**, select the study and tap **Edit → Findings**. A report PDF made before is not changed: tap **Report** to make a new one.
- **Findings missing in the report:** the study was finished without the form. Add them with **Edit → Findings**, then make the report again.

Setup and making the form: external-web-applications.md, section *Web Apps in Study*.

---

## 2. Making a Report

1. Open the study:
   - From **Review** (images of the current or selected study), tap **Report**, or
   - In **Archive**, select a study folder and tap **Report** (includes the images in the selected study folder).
2. The **Report** screen shows a live preview of the report pages and, at the bottom, the study's images.
3. Choose which images go into the report by tapping thumbnails to include or exclude them (you must select **at least one image** to create a report). Tap **All / None** to select or clear all images.
4. Adjust report options on the right-hand panel if needed:
   - **Orientation:** **Portrait** or **Landscape**.
   - **Layout:** Choose **Per page** (fixed grid) or **Per row** (see [Section 3](#3-layouts)).
   - **Page size:** Select a standardized paper size — **ISO A4**, **Letter**, **ISO A3**, **ISO A5**, **ISO A6**, or **100 x 148 mm (Hagaki)**.
   - **Mode:**
     - **Default:** Standard report with all study/patient information and images.
     - **Anonymize:** Excludes all patient information from the report header. Findings from a Run in Study web app are shown unchanged.
     - **Only images:** Contains only the images, with no study information, findings, file names, or dates.
   - **Notes:** Edit the notes text for this report (**Notes before images** or **Notes after images**).
5. Tap **Save** to save the report as a PDF into the study folder, or tap **Print** to send it directly to a connected network printer.
   - *Note:* In the updated print spooler, tap **Cancel** directly if you need to cancel printing.

**Settings persistence on the Report screen:**
- Changes to **Orientation**, **Layout**, **Page size**, and **Mode** made on the Report screen are **remembered as the new defaults** for future reports.
- **Notes** edited on the Report screen apply to the **current report only**.

### Browsing the Preview

- Drag the pages left or right; they scroll freely so you can view two pages side by side. The arrow buttons move one page at a time, and the page counter shows the page nearest the center.
- Thumbnails belonging to the currently centered page are highlighted.
- Tap a page to open it full-screen. In full-screen view, zoom in using pinch, double-tap, or the zoom buttons, and turn pages by **swiping left/right** or using the arrow buttons.

---

## 3. Layouts

### Images per Page (`1, 2, 3, 4, 6, 8, 9`)

Every page holds the same fixed grid of images for a uniform, predictable layout:

| Per page | Portrait | Landscape |
|---|---|---|
| **1** | 1 × 1 | 1 × 1 |
| **2** | 1 column, 2 rows | 2 columns, 1 row |
| **3** | 1 column, 3 rows | 3 columns, 1 row |
| **4** | 2 × 2 | 2 × 2 |
| **6** | 2 columns, 3 rows | 3 columns, 2 rows |
| **8** | 2 columns, 4 rows | 4 columns, 2 rows |
| **9** | 3 × 3 | 3 × 3 |

With wide images (e.g., 16:9), image frames are only as tall as the images need, so part of the page may remain empty. Choose more images per page or a **Per row** layout to use paper space more efficiently.

### Images per Row (`2–6`)

Images are placed in rows of the chosen width (`2` to `6`), and as many rows as fit are placed on each page. This uses paper space most efficiently and is the **default** (**4 per row, Portrait**).

### How Images Look on the Page

- Each image sits in a frame with the **file name** and **capture date** above it and its **image notes** below it. On narrow frames, the date is omitted so the file name stays readable.
- All frames in a row share the same height, and their images are centered at the same level even when only some images have notes.
- Image notes (created in **Review → Notes**) display up to **4 lines**; longer notes are shortened.
- Image annotations from Image Review are shown on the reported image.
- Images are never cropped or distorted.

---

## 4. Report Settings and Presets

Report settings define the defaults applied to every new report and to Auto reporting.
Access them via **Settings > Archive > Report Settings**, or directly from the **Report** screen by tapping the **Report settings** button in the top right.

| Setting | Description |
|---|---|
| **Report preview** | Shows three sample pages built with the current settings — the first page, a full middle page, and the last page (with notes and signature) — so changes are visible immediately. Patient info is excluded from this preview. Includes a sample findings block when a Run in Study web app is enabled (FW 261214+). |
| **Header image** | Image at the top of the first page (e.g., hospital logo). Upload a **JPG** or **PNG** from the **root folder of USB storage** or via the **Remote Configuration** web page. Recommended resolution is around **2048 x 256** (aspect ratio ~**8:1 to 10:1**). Shown whole (never cropped) and takes at most half of the first page. |
| **Image at the end of report** | Doctor's signature or institution stamp placed after the ending notes. Upload a **JPG** or **PNG** from the **root folder of USB storage** or via **Remote Configuration**. Printed at its **natural size** and **never enlarged** (a very large image is reduced to fit the page). If it does not fit at the end of the last page, it moves to a new page. |
| **Footer text** | Markdown text placed at the **bottom left** of every page. |
| **Notes before images** | Default Markdown text on the first page between the study information and the images. Can be overridden per report on the Report screen. |
| **Notes text (after images)** | Default Markdown text after the last image (e.g., findings or diagnosis). Can be overridden per report on the Report screen. |
| **Page size** | Default paper size for reports and printing (**ISO A4**, **Letter**, **ISO A3**, **ISO A5**, **ISO A6**, **100 x 148 mm (Hagaki)**). |
| **Orientation** | **Portrait** or **Landscape**. |
| **Layout** | **Per page** (`1, 2, 3, 4, 6, 8, 9`) or **Per row** (`2–6`) using the slider. Default is **4 per row, Portrait**. |
| **Study info on first page only** | **On:** full study information appears only on page 1; pages 2+ show a one-line summary (study, patient, ID, date, page number). **Off:** full header table repeats on every page. |
| **Auto reporting** | Automatically generates a report: **Disabled** (default), **Print**, **PDF**, or **Instant print** (see [Section 5](#5-auto-reporting-and-instant-print)). |

*Markdown support:* Notes texts and footer text support simple Markdown formatting, such as `**bold**`, `*italic*`, `# heading`, and bullet/numbered lists.

---

## 5. Auto Reporting and Instant Print

**Auto reporting** is **disabled by default**. When enabled, reports are generated using the current Report Settings, include all images of the study, and always use **Default** mode. At the end of a study, a confirmation dialog prompts to confirm printing or saving:

- **Print:** Automatically generates the report when the study finishes and sends it to the selected default network printer.
- **PDF:** Automatically generates the report when the study finishes and saves it as a PDF in the study case folder.
- **Instant print:** When the printer and report settings are configured properly, printing starts automatically **during the study** as soon as enough images are captured to fill a page. The remaining pages (with the last images, notes after images, and the signature) are printed at the end of the study.
  - Because full pages are printed early, earlier pages cannot be rearranged later.
  - Findings from a Run in Study web app (FW 261214+) exist only once the study is finished, so they are printed at the end, before the notes after images.
  - When a closed study is continued (**Append**), newly captured images are printed after the pages already printed.

*Note on printer setup:* **Print** and **Instant print** require an active network connection and a default network printer selected under **Settings > Printer** (USB-tethered printers are not supported).

---

## 6. Remote Configuration and API

- **Remote Configuration web page:** Under the **Report Settings** section, administrators can upload/delete header and signature images and configure page size, orientation, layout, study info on first page only, auto reporting, footer text, notes before images, and notes after images (multi-line fields save when clicking outside the field).
- **Device HTTP API:** All report settings can be read and configured over the device API (see `api.md` under *Supported settings fields*, including `auto_report`, `report_landscape`, `report_layout`, `report_page_size`, `report_mode`, `report_study_info_first_page_only`, `report_header_notes_text`, `report_notes_text`, `report_footer_text`, and deprecated `report_page_layout`).

---

## 7. System Setup and Frequently Asked Questions

### Institution Details Setup

To configure the **Institution name**, **Department name**, **Location**, and **Device title** displayed in report headers, navigate to **Settings > System > Patient info**.

### Frequently Asked Questions

- **The report has empty space at the bottom of the pages.**
  With a fixed number of images per page and wide (e.g., 16:9) images, the frames shrink to fit the images and the rest of the page stays empty. Choose more images per page, or switch to a **Per row** layout.
- **Why does the first page have fewer images than the others?**
  The first page also holds the header image, study information, and *Notes before images*. When there is not enough room left for a full row, the images start on the next page.
- **The date above some images is missing.**
  In narrow frames (many images per row on small paper), the capture date is omitted so the file name remains readable. Choose fewer images per row or a larger page size.
- **An image note is cut off.**
  Image notes display at most **4 lines** on the report. Shorten the image note, or place longer observations in the report notes.
- **The signature is on a separate page.**
  The signature/end image is printed at natural size and never shrunk just to squeeze it onto the previous page; if it does not fit after the notes, it moves to a new page. Use a smaller signature image or shorter notes.
- **The header image looks small.**
  The header image is limited to at most half of the first page and keeps its proportions, so a very tall image is reduced. A wide, short logo image (around 2048 x 256, ~8:1 to 10:1) works best.
- **Each page repeats the patient information.**
  Turn on **Study info on first page only** in Report Settings.
- **Patient data must not appear on the report.**
  Choose Mode **Anonymize** on the Report screen (excludes all patient information), or **Only images** for images without any study information, file names, or dates. *Anonymize* does not filter findings from a Run in Study web app: check that they contain no patient data, or use **Only images**.
- **After a firmware update, the report layout changed.**
  Older layout settings are converted automatically: previous layouts map to the same orientation and number of images per page, while devices using the previous default now use the new default (**Portrait, 4 per row**).
