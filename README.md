<img src="docs/icon.png" width="88" alt="MouseTuner">

# MouseTuner

[English](README.md) · [简体中文](README.zh-CN.md)

A native macOS menu bar app for customizing how your mouse and trackpad behave.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/scroll-dark.webp">
  <img alt="The Scrolling panel, showing the Scroll Curve, its parameters and a live preview" src="docs/shots/scroll-light.webp">
</picture>

The Scrolling panel: the Scroll Curve, its five parameters, and a preview that reacts while you drag.

## What it does

- **Smooth scrolling.** Replaces the discrete steps of a wheel mouse with pixel-level inertial scrolling. Trackpads and the Magic Mouse pass through untouched.
- **Scroll inversion.** Flips wheel direction on its own, independently of the system's natural scrolling, so a mouse and a trackpad no longer have to agree.
- **Scroll curve editor.** Tune step, acceleration, acceleration window, duration and decay, and feel the change as you drag.
- **Button mapping.** A trigger can be a click, a double click, a long press, a four-way drag, a chord of two buttons, hold plus scroll, or a mouse gesture you draw yourself. An action can send a keyboard shortcut, run a system action, open an app or a URL, or run a script.
- **Mouse gestures.** Hold a button, draw a shape and let go, and its action runs. Record a gesture by drawing it once; where it starts and which way it goes matter, size and position do not. One button can hold several. There is one to try on [mousetuner.com](https://mousetuner.com).
- **Modifier hold.** Hold a mouse button to hold a modifier key such as Fn, and release it on button up. This is the hardware half of push-to-talk dictation.
- **Pan while held.** Turn pointer movement into scrolling while a button is down, the way a hand tool works in a map or a canvas.
- **Per-app overrides.** Scroll curves and button mappings can change with the frontmost app.
- **Ignore trackpad touches.** Palms resting on the trackpad while you type stop counting. Either switch the built-in trackpad off whenever a mouse is connected, or shade bands along its edges, so a touch that lands there counts as a palm wherever it slides next.
- **Input source switching.** Switch input sources automatically by app, or by the domain of the current browser tab.
- **Logitech mouse settings.** On a recognized Logitech mouse, change DPI and SmartShift, and see battery level and button count.

Smooth scrolling and button mapping work with any mouse. DPI and SmartShift settings are available on the Logitech models MouseTuner recognizes.

## Screens

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/buttons-dark.webp">
  <img alt="The Button Mapping panel, showing triggers and the actions they fire" src="docs/shots/buttons-light.webp">
</picture>

Button Mapping: a button holds a list of triggers, and every trigger points at exactly one action. Both can be overridden per app.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/trackpad-dark.webp">
  <img alt="The Trackpad panel, showing the ignore zone along the trackpad's edges and a slider for each edge" src="docs/shots/trackpad-light.webp">
</picture>

Trackpad: ignore touches whenever a mouse is connected, or only in the shaded bands along the edges, sized per edge.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/device-dark.webp">
  <img alt="The Device panel, showing DPI, SmartShift, battery level and button count for a recognized mouse" src="docs/shots/device-light.webp">
</picture>

Device: DPI, SmartShift, battery level and button count on a recognized Logitech mouse.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/inputsource-dark.webp">
  <img alt="The Input Source panel, showing per-app and per-domain rules" src="docs/shots/inputsource-light.webp">
</picture>

Input sources: switch by app, or by the domain of the current browser tab.

## Requirements

macOS 15 or later. Universal binary for Apple silicon and Intel.

## Install

Download [MouseTuner.dmg](https://github.com/mousetuner/mousetuner/releases/latest/download/MouseTuner.dmg) — signed with a Developer ID and notarized, under 5 MB — or install it with Homebrew:

```
brew install --cask mousetuner/tap/mousetuner
```

On first launch MouseTuner asks for Accessibility permission. Smooth scrolling, button mapping and trackpad edges need it to receive scroll and button events system-wide. Input Monitoring is *not* required.

## Price

$9.90 once, or ¥68 in China. Not a subscription.

One license key activates up to 3 machines and includes updates for the life of the license. Before buying there is a 30-day trial with every feature unlocked, no account and no payment method. Refunds are 14 days, no questions asked.

## Privacy

No account. No analytics. No crash reporter.

MouseTuner goes online only to register the trial, to activate and verify a license, and to check for updates. License requests carry a hash of the license key and a hash of a machine fingerprint, and nothing about how you use the app. What personal data is collected, why, and how long it is kept: [mousetuner.com/privacy](https://mousetuner.com/privacy).

## Links

- Website: [mousetuner.com](https://mousetuner.com)
- Documentation — every trigger and action, the settings panels, the glossary: [mousetuner.com/docs](https://mousetuner.com/docs)
- Changelog: [mousetuner.com/changelog](https://mousetuner.com/changelog)
- Bug reports: [Issues](https://github.com/mousetuner/mousetuner/issues)

The app ships in English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French and Spanish.

Logitech, MX Master and other product names are trademarks of their respective owners. MouseTuner is independent software, not affiliated with or endorsed by Logitech.
