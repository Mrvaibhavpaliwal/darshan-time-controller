# श्रीनाथजी दर्शन समय कंट्रोलर (Shrinathji Darshan Time Controller)

Single-page LED screen poster & MP4 video generator for Shrinathji Temple darshan timings.

## Features
- **Compact Darshan Timing Editor**: Single-row `प्रातः (M) / सायं (S)` & `फुटर सहित / बिना फुटर` toggles, `− / +` hour steppers (hold-to-repeat), `00 / 15 / 30 / 45` quick minute tags, 2-digit auto-advance, keyboard arrows & collapsible cards.
- **Default Timings (AM default)**:
  - **प्रातः (Mangla/M)**: `06:00`, `07:30`, `09:15`, `11:15`
  - **सायं (Sandhyakaal/S)**: `03:45`, `04:45`, `05:15`, `नहीं खुलेंगे`
- **2×2 Download & Export Grid**: Single PNG, Single MP4, Dual PNG (With + Without Footer), and Dual MP4 (With + Without Footer).
- **Android-Safe MP4 Export**: H.264 `.mp4` (`mp4-muxer` + WebCodecs) with software-first mode on Android, stall watchdog, automatic fallback to `MediaRecorder`, `10/15/25/30 FPS`, and collapsible diagnostic/error log.
- **9 Pre-loaded Information / Cover / Cyber Security / Welcome Pages** arranged in `series.json` and interleaved at even positions (`2, 4, 6, …`) with Darshan Time at odd positions (`1, 3, 5, …`).

## Saving Future Templates Across All Devices
1. **Automatic GitHub Sync (Recommended — free, no server needed)**
   - Create a **Fine-Grained Personal Access Token** in GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens.
   - Select **only** `Mrvaibhavpaliwal/shrinathji-darshan-controller` with **Contents: Read and write** permission.
   - Open **टेम्पलेट** tab → **⚙ सिंक सेटिंग्स** → paste the token and tap **सेव करें** (stored **only** in that browser's `localStorage`; never committed to GitHub).
   - Whenever you add/reorder/rename/hide templates, tap **☁ सभी डिवाइस पर सेव करें**. All other devices automatically load the updated `series.json` and new images within ~30–60 seconds (or via **↻ रिफ्रेश**).
   - Viewing devices (like your father's phone) **do not need any token**.
2. **Offline Backup (`.json`)**
   - Tap **⬇ सीरीज़ बैकअप (.json)** to download a single backup file including all custom images, and **⬆ सीरीज़ इम्पोर्ट (.json)** on another device.
