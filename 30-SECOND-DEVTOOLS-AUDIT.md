# 30-Second DevTools Zero-Upload Privacy Audit

Anyone can verify that **Flintlo PDF** (`https://pdf.flintlo.com/`) processes documents 100% locally with **0 bytes uploaded**:

## Step-by-Step Verification

1. Open [https://pdf.flintlo.com/](https://pdf.flintlo.com/) in Chrome, Edge, Brave, or Firefox.
2. Press **`F12`** (or `Cmd + Option + I` on macOS) and open the **Network** tab.
3. Click **Clear** (`🚫`), then either:
   - Turn off your **Wi-Fi**, **or**
   - Switch DevTools Network throttling from `No throttling` to **`Offline`**.
4. Drop any PDF into **Merge**, **Split**, **Fill & Sign**, **True Redact**, **PDF → Images**, or **Table → CSV** and export the result.

## Expected Result

- Every operation completes locally in browser RAM.
- The DevTools **Network** tab shows **0 B transferred** for your document.
- Only the initial static app load (and optional one-time Pro license key activation) uses the network. Once cached as an offline PWA, the app launches and runs with Wi-Fi completely turned off.
