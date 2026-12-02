# telegram experiments

small interaction and motion experiments built natively inside [Telegram-iOS](https://github.com/TelegramMessenger/Telegram-iOS) with swift, uikit, core animation, and metal.

these explore how existing telegram moments can feel more alive while staying native to the codebase, with no third-party ui or animation frameworks.

like it? 🌟 [leave a star on github](https://github.com/kaganin/telegram-experiments): it helps others discover these experiments.

want to follow my journey? 🔗 [find me on x](https://x.com/kaganin).

## view-once voice burn

when a view-once voice message plays, its waveform burns right-to-left like a fuse toward the 🔥 flame icon. once playback finishes, a playful campfire flame sweeps upward through the bubble in metal, then `Expired voice message` rises cleanly from below and pushes the chat upward together.

<img src="Media/view-once-voice-burn.gif" width="420" alt="view-once voice message burning upward in Telegram iOS">

[watch 5K 60fps master (MP4) →](https://github.com/kaganin/telegram-experiments/releases/tag/v1.0) · [browse buildable fork branch →](https://github.com/kaganin/Telegram-iOS/tree/experiments/view-once-voice-burn)

**swift · metal · uikit · core animation**

[open the experiment →](Experiments/ViewOnceVoiceBurn/README.md)

## license

original standalone source files (`VoiceEmberShaders.metal`, `VoiceEmberEffectView.swift`) are available under the [MIT license](LICENSE).

patches modifying upstream `Telegram-iOS` files follow `Telegram-iOS`’s GNU GPLv2 terms.
