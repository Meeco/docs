# Supported Browsers

This policy covers the SVX administration consoles: the SVX Portal and the SVX Wallet Dashboard.

1. **Supported browsers.** The current stable release and the previous stable release (N and N−1) of Microsoft Edge and Google Chrome.
2. **Supported operating systems.** Every Windows desktop version that Microsoft currently supports with security updates, including Windows 11 and Windows 10 under Extended Security Updates. When Microsoft ends support for a version, so do we.
3. **Release cadence.** Edge and Chrome ship a new stable release about every four weeks. Supporting N and N−1 covers roughly the last eight weeks of releases, which matches managed enterprise update rings.
4. **How we check it.** Automated end-to-end tests run on Chromium, the engine shared by Edge and Chrome. Before each release, the core administrator tasks are checked by hand in the current Edge and Chrome on Windows 11.
5. **Defects.** A fault that occurs only in a supported browser is treated as a product defect with the same priority as any other.
6. **Other browsers.** Other browsers, including Firefox and Safari, may work but are not tested. Internet Explorer and the legacy (pre-Chromium) Edge are not supported.
7. **Settings needed.** JavaScript and cookies enabled for the console's domain. Passkey sign-in to the SVX Portal and the SVX Wallet Dashboard uses Windows Hello or a security key through the browser's WebAuthn support.
