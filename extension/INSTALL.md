# Install Viewport Lab

1. Extract `extension.zip`.
2. Open `chrome://extensions`.
3. Enable Developer mode.
4. Select **Load unpacked** and choose the extracted `extension/` folder.
5. Open an HTTP or HTTPS website. Drag the panel header to move it; the minus button collapses it.

Choose a device, OS version, browser user-agent and orientation. Select **Apply device to this tab** to apply viewport metrics, DPR, touch behaviour, orientation and user-agent through Chrome DevTools Protocol. Run **Live audit** to inspect performance and responsive signals. **Copy report** copies the metrics and findings; **Export PNG** downloads a screenshot of the visible tab. **Reset device** removes emulation.

Accuracy limits: this runs in Chromium/Blink. iPhone/Safari presets do not turn Chrome into Apple's WebKit. Other browser names are user-agent profiles rather than independent browser engines. The emulator does not replace a real handset or reproduce OEM firmware, browser chrome, GPU or physical panel behaviour.

The extension needs debugger permission for active-tab emulation and downloads permission for PNG export. Recent audit summaries are kept locally in chrome.storage.local.
