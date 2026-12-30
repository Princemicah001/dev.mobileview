# Viewport Lab

Responsive website testing workspace plus a movable Chrome extension for live device emulation and page audits.

## Features

- 122 device profiles across iPhone, Samsung Galaxy A/S, Huawei, TECNO, Infinix and itel.
- CSS viewport, panel resolution and DPR shown separately, with portrait and landscape.
- A Chrome extension overlay for applying device metrics, touch emulation, orientation and user-agent profiles to the active tab.
- Live diagnostics for performance timing, paint, layout shifts, long tasks, resources, horizontal overflow, rendering, animations, compatibility signals and basic usability/accessibility signals.
- Heuristic quality scores, local audit history, clipboard reports and PNG screenshots.
- Web previews for URLs, localhost projects, single HTML files and static project folders.

## Run locally

From the repository root:

```bash
python3 -m http.server 4173
```

Open http://localhost:4173.

## Install the extension

1. Open chrome://extensions.
2. Enable Developer mode.
3. Select Load unpacked and choose the extension/ directory.
4. Visit any http:// or https:// website.
5. Use the floating Viewport Lab panel to select a device, apply emulation, audit, copy a report or export a PNG.

## Important accuracy limits

The extension uses Chrome DevTools Protocol. It changes the current Chromium tab's CSS viewport, device-pixel ratio, touch emulation, orientation and user-agent string. It does not reproduce the handset firmware, browser chrome, GPU, fonts, carrier network or physical display hardware.

Selecting an iPhone/Safari profile does not turn Chrome's Blink engine into Apple's WebKit. Samsung Internet, Huawei Browser, Firefox and Edge profiles are user-agent profiles; they do not install or execute those browser engines. Use the extension for responsive layout and current-Chromium checks, then verify engine-specific issues in real browsers and physical devices.

Some device entries are explicitly labelled approximate. Android display scaling can also be changed by the user. The web dashboard uses an iframe preview for convenience; some sites block embedding. Open those pages in a new tab and use the extension.

Uploaded project folders are best-effort static previews. Projects requiring package installation, server routes, relative module imports or build tooling should be started locally and tested through a localhost URL.

## Audit score methodology

Scores are heuristic diagnostics based on browser timing entries and DOM checks. They are not Lighthouse, WebPageTest, WCAG certification or browser compatibility sign-off. LCP/CLS and long-task observations are best collected after applying a device profile and reloading the page. The extension stores the latest 30 summaries locally in chrome.storage.local; it does not upload page content to an analytics service.

## Device sources

The iPhone 17, 17 Pro, 17 Pro Max and iPhone Air panel resolutions are from Apple's technical specifications; logical viewport sizes are derived at 3× scale:

- https://support.apple.com/en-us/125089
- https://support.apple.com/en-us/125090
- https://support.apple.com/en-us/125091
- https://support.apple.com/en-euro/125092

Samsung specifications:

- https://www.samsung.com/africa_en/smartphones/galaxy-s/galaxy-s26-black-256gb-sm-s942bzkoafb/
- https://www.samsung.com/in/smartphones/galaxy-a/galaxy-a57-5g-awesome-navy-256gb-sm-a576bdbgins/

## Deployment

The web workspace is a static Vercel deployment connected to this repository. Download and install the Chrome extension locally from extension.zip; browser extensions cannot be installed remotely by the Vercel website.
