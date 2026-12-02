# Accessibility

The SVX administration consoles are the SVX Portal and the SVX Wallet Dashboard. Both are web applications that run in a standard browser, with no plug-in or local installation.

## Standard

Both consoles are designed to conform with the Australian ICT accessibility standard, AS EN 301 549:2020 (Accessibility requirements for ICT products and services). Its web requirements (clause 9) are WCAG 2.1 Level AA. We test both consoles against WCAG 2.2 Level AA, which includes every WCAG 2.1 Level AA success criterion.

## Accessibility features

As well as meeting WCAG 2.2 Level AA, both consoles provide:

- A language setting, English or Japanese, applied to every page.
- No animation when the Windows **Animation effects** setting is off.
- Sign-in that does not depend on biometrics. A passkey can use a PIN or a security key instead of a fingerprint or face, and the SVX Portal also accepts a password.

## Supported browsers

| | Browser | Supported versions |
| :---: | --- | --- |
| <img src="/.gitbook/assets/browser-edge.svg" alt="Microsoft Edge logo" width="32"> | Microsoft Edge | Current and previous stable release |
| <img src="/.gitbook/assets/browser-chrome.svg" alt="Google Chrome logo" width="32"> | Google Chrome | Current and previous stable release |

- **Operating systems.** Every Windows desktop version that Microsoft currently supports with security updates, including Windows 11 and Windows 10 under Extended Security Updates. When Microsoft ends support for a version, so do we.
- **Release cadence.** Edge and Chrome ship a new stable release about every four weeks. Supporting the current and previous releases covers roughly the last eight weeks of releases, which matches managed enterprise update rings.
- **How we check it.** Automated end-to-end tests run on Chromium, the engine shared by Edge and Chrome. Before each release, the core administrator tasks are checked by hand in the current Edge and Chrome on Windows 11.
- **Defects.** A fault that occurs only in a supported browser is treated as a product defect with the same priority as any other.
- **Other browsers.** Other browsers, including Firefox and Safari, may work but are not tested. Internet Explorer and the legacy (pre-Chromium) Edge are not supported.
- **Settings needed.** JavaScript and cookies enabled for the console's domain. Passkey sign-in uses Windows Hello or a security key through the browser's WebAuthn support.

## User guides

- [Portal Tutorials](../../guides/portal-tutorials/README.md)

## Report a problem

If something in the SVX Portal or the SVX Wallet Dashboard stops you from completing a task, tell us through the [SVX Helpdesk](https://meecosystem.atlassian.net/servicedesk/customer/portal/4). Include the page, the browser and version, and any assistive technology you use.
