# Viewport Lab

A responsive mobile-device testing workspace with a draggable Chrome extension for live-tab device emulation and diagnostics.

## Included

- 122 profiles: 35 Apple iPhones, 58 Samsung Galaxy A/S devices, 8 Huawei, 8 Infinix, 8 TECNO and 5 itel.
- CSS viewport, physical panel resolution and device-pixel ratio displayed separately.
- Portrait and landscape orientation.
- Browser user-agent profiles for Safari, Chrome, Samsung Internet, Huawei Browser, Firefox, Edge and Opera.
- Live URL and localhost preview, single HTML upload, and best-effort static project-folder upload.
- Manifest V3 Chrome extension: draggable overlay, active-tab device metrics, DPR, touch emulation, orientation and selected user-agent.
- Live-page audit: navigation timing, FCP/LCP where available, CLS, long tasks, transfer size, resource count, JS/resource errors, horizontal overflow, image issues, animation activity, text sizing, touch targets, alt text, labels and link names.
- Heuristic category scores, recent local audit history, clipboard reports and PNG screenshots.

## Run locally

From the repository root:

```bash
python3 -m http.server 4173
```

Open http://localhost:4173.

## Install the Chrome extension

1. Download and extract the repository ZIP.
2. Extract the included `extension.zip` file.
3. Open `chrome://extensions` in Chrome and enable Developer mode.
4. Choose **Load unpacked** and select the extracted `extension/` directory.
5. Visit an ordinary HTTP or HTTPS website. Drag the floating panel to reposition it.
6. Choose a device, OS and browser profile, select orientation, then choose **Apply device to this tab**.
7. Run **Live audit**, **Copy report** or **Export PNG**. Use **Reset device** to turn emulation off.

The extension asks for Chrome debugger permission because active-tab device emulation uses Chrome DevTools Protocol. It stores up to 30 audit summaries locally using chrome.storage.local; it does not upload page content to a remote analytics service.

## Emulation accuracy

The extension changes the active Chromium tab's CSS viewport, device-pixel ratio, touch emulation, orientation and user-agent string. This is not the same as running a physical handset.

- An iPhone/Safari profile changes device metrics and the user-agent; it does not change Chromium's Blink engine into Apple's WebKit.
- Samsung Internet, Huawei Browser, Firefox and Edge selections are user-agent profiles, not separate browser engines.
- OEM firmware, system UI, browser toolbars, physical panel behaviour, fonts, GPU, carrier/network conditions, Android display zoom and manufacturer-specific rendering are not reproduced.
- CSS viewport, physical panel resolution and DPR are separate values. Device and OS display settings can change the effective viewport.
- Some Huawei, TECNO, Infinix and itel profiles are marked approximate. Samsung coverage is a representative selection of A/S models, not every Samsung SKU.
- iPhone models are limited to the OS versions shown as supported in the picker. Newer models are not assigned older iOS versions they cannot run.

The web workspace uses an iframe for convenience. Some websites block iframe previews. Open those sites in a new tab and use the floating extension for a live audit and screenshot. Uploaded project folders are best-effort static previews; Vite/Next/Node builds, server routes, module imports and backend code should be run locally and tested through a localhost URL.

## Scoring

Category scores are heuristics from browser performance entries and DOM checks. They are not Lighthouse, WebPageTest, WCAG certification or a browser compatibility sign-off. Performance signals such as LCP, CLS and long tasks are best measured after applying a profile and reloading. Use real browsers and physical devices before production sign-off.
