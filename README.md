# 豆豆 Doudou

![Doudou macOS desktop companion](media/hero-thumbnail.png)

**豆豆** is a macOS AI desktop companion that lives above your Dock. It walks around, shows little status moods, plays animated actions, and opens a warm chat interface when you need a small presence on your screen.

This repository is the public project showcase for sharing the idea, design, and current feature set.

## What It Does

- Lives on the macOS Dock as an animated desktop companion.
- Switches between actions such as idle, eating, happy, walking, fishing, petting, sleeping, bored, and music mode.
- Tracks companionship and hunger-style status values with visual bars.
- Opens a compact interaction menu for chat, reminders, music, size control, and animations.
- Supports a DeepSeek-compatible chat backend for the larger AI chat window.
- Includes reminder bubbles, schedule prompts, music companion cards, launch-at-login support, and first-run onboarding.

## Animation Gallery

![Doudou animation gallery](media/animation-gallery.png)

## Tech Stack

- Swift and AppKit for the native macOS app.
- `CVDisplayLink` for frame-driven desktop movement.
- `AVFoundation` and GIF frame rendering for transparent animations.
- macOS Keychain and local preferences for private configuration.
- DeepSeek-compatible Chat Completions API support.
- Universal macOS build target: Apple Silicon and Intel.

## Project Status

豆豆 is currently a personal macOS build and active prototype. The public page is safe to share as a portfolio/demo project. Public binary distribution will come after the AI key handling is moved behind a proper server-side proxy.

Private test builds can be shared separately with people who need to try the app.

## Privacy Notes

The app is designed as a local desktop companion. It does not need user accounts or analytics. Chat content is only sent when an AI endpoint is configured.

For public distribution, private API keys should stay on a server-side proxy instead of being bundled inside the app.

## License

MIT License. See [LICENSE](LICENSE).
