# View-Once Voice Burn

An in-app interaction and shader experiment built natively inside Telegram iOS. When a view-once voice message plays, its waveform burns right-to-left like a fuse toward the 🔥 icon with height-synced ember droplets. At playback completion, a custom Metal campfire flame consumes the extracted voice bubble bottom-up before `Expired voice message` enters smoothly from below and pushes the chat history upward on a matched spring.

<img src="../../Media/view-once-voice-burn.gif" width="420" alt="view-once voice message burning upward in Telegram iOS">

- **5K 60fps Master MP4:** [Download from Release v1.0](https://github.com/kaganin/telegram-experiments/releases/tag/v1.0)
- **Full Buildable Fork Branch:** [`kaganin/Telegram-iOS@experiments/view-once-voice-burn`](https://github.com/kaganin/Telegram-iOS/tree/experiments/view-once-voice-burn)

## What changed

1. **Right-to-left burning waveform fuse (`AudioWaveformComponent.swift`)**
   - Preserves Telegram’s native right-to-left view-once fuse direction (burning back toward the 🔥 flame badge) while heating the advancing front (`white → orange → yellow`) and spawning playful rising droplets proportional to each bar’s height.
2. **Bottom-up Metal flame dissolve (`VoiceEmberShaders.metal`, `VoiceEmberEffectView.swift`)**
   - Custom `CAMetalLayer` vertex/fragment shader draws an organic dancing campfire wave with a glowing ember seam and rising spark particles.
   - Metal pipeline state is prewarmed (`VoiceEmberEffectView.prewarm()`) before playback completes and synchronized to Frame 0 of the bubble snapshot handoff, with zero pre-ignition hitch and zero blank frames.
   - Supports multiple burn origins (`.bottomUp` default, plus 4 corners and `.circleFireCenter`).
3. **Synchronized expired reveal & spacing (`ChatMessageContextControllerContentSource.swift`, `ChatMessageActionBubbleContentNode.swift`, `ChatMessageBubbleItemNode.swift`)**
   - `Expired voice message` matches the vertical spacing between the `Today` date capsule and the first chat bubble, enters smoothly from below once the blur clears, and pushes messages + date headers above it upward together on a `0.5s` spring.
4. **Upstream 🔥 countdown ring fixes (`SemanticStatusNodeSecretTimeoutContext.swift`)**
   - Guards `position == 0.0` AudioQueue warmup extrapolation so the outer countdown ring no longer starts shrinking and then snaps back to full during the first ~400ms.
   - Draws a full 360° closed ring at `progress <= 0.0005` instead of CoreGraphics’s degenerate 0° `startAngle == endAngle` dot (eliminating the single-frame ring pop-in) and synchronizes dust particles to actual playback start.

## Implementation

| Area | Files |
| --- | --- |
| Metal flame wave, ember rim & rising sparks | `Sources/VoiceEmberShaders.metal` |
| `CAMetalLayer` renderer, `prewarm()`, multi-origin modes | `Sources/VoiceEmberEffectView.swift` |
| R→L burning waveform fuse & droplets | `AudioWaveformComponent.swift` *(in feature patch)* |
| View-once 🔥 countdown ring warmup & full-360° fixes | `SemanticStatusNodeSecretTimeoutContext.swift` *(in feature patch)* |
| Extracted bubble burn handoff, expired spacing & upward push | `ChatMessageContextControllerContentSource.swift`, `ChatMessageBubbleItemNode.swift`, `ChatMessageInteractiveFileNode.swift`, `ChatMessageActionBubbleContentNode.swift`, `ContextControllerExtractedPresentationNode.swift`, `ContextSourceContainer.swift` *(in feature patch)* |

## Performance & Accessibility

- **100% native:** Swift, Metal, UIKit, and CoreAnimation, with zero third-party UI or animation libraries.
- **Zero-hitch handoff:** Pipeline prewarm + Frame-0 snapshot alignment keeps the bubble locked in place at a steady 60 fps.
- **Reduce Motion:** Checks `UIAccessibility.isReduceMotionEnabled` and degrades cleanly without custom ember particles or spring push.

## Apply to `Telegram-iOS`

Tested against `TelegramMessenger/Telegram-iOS` tag `release-13.2` (`24638bc69b`):

### Option A: Apply production feature patch directly

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 24638bc69b
git apply /path/to/Patches/telegram-ios-feature.patch
```

Optional: also apply the sanitized debug-only offline simulator chat harness (uses placeholder peer `"Alex"`, requires no Telegram login):

```sh
git apply /path/to/Patches/telegram-ios-offline-demo.patch
```

Then build for iOS Simulator and launch with `--ember-demo --ember-dark --ember-clean-ui --ember-autoplay` (add `--ember-black-bg` for pure `#000000` solid chat wallpaper).

### Option B: Clone the ready branch directly

```sh
git clone --recursive -b experiments/view-once-voice-burn https://github.com/kaganin/Telegram-iOS.git
```

## License

- `Sources/VoiceEmberShaders.metal` and `Sources/VoiceEmberEffectView.swift` are original standalone files licensed under the [MIT license](../../LICENSE).
- `Patches/*.patch` modify upstream `Telegram-iOS` files and follow `Telegram-iOS`’s GNU GPLv2 license.
