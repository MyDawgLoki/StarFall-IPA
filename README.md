<p align="center">
  <img src="docs/icon.png" alt="StarFall app icon" width="200">
</p>

# StarFall

StarFall is an iPhone app that lets an AI assistant see and operate your phone: it reads the screen, taps, swipes, types, presses buttons and opens apps for you. Talk to it by voice or text, or start a hands-free call with the Action Button.

This repository only holds the released app. **[Download StarFall.ipa (latest release)](https://github.com/MyDawgLoki/StarFall-IPA/releases/latest)**

**Requires iOS 27.0 or later.** Phone control relies on device input services that earlier iOS versions don't have, so StarFall won't install on anything older.

## Supported AI models

| Provider | What you need |
|---|---|
| **OpenAI** | An API key |
| **Claude** (Anthropic) | An API key |
| **Gemini** (Google) | An API key |
| **Grok** (xAI) | An API key (also used for Grok voices) |
| **OpenRouter** | An API key, or sign in to make one. Hundreds of models, including free ones |
| **Local LLMs** | Any OpenAI-compatible server on your computer (Ollama, LM Studio, llama.cpp, vLLM) |

## Install

1. Register your Apple account as a developer: [developer.apple.com/account](https://developer.apple.com/account/) (sign in and accept the agreement; a free account works).
2. Install [GetZeus.app](https://getzeus.app/) on your computer (on Windows, install iTunes first).
3. Plug in your iPhone, tap **Trust This Computer**, then turn on **Developer Mode** (Settings › Privacy & Security › Developer Mode).
4. Open Zeus and follow the steps.
5. Install [StarFall.ipa](https://github.com/MyDawgLoki/StarFall-IPA/releases/latest) through the Zeus app on your iPhone.

Certificates last a year. With a free Apple account, apps need a **Refresh** every 7 days: open Zeus on the iPhone and tap Refresh All.

Then, in StarFall:
1. **Pair:** Settings › Pairing › **Pair on this iPhone**, and enter the code StarFall shows in Settings › Privacy & Security › Developer Mode. No computer needed.
2. **Loopback VPN:** StarFall uses its built-in VPN on a paid developer account. On a free account, get [WireGuard](https://apps.apple.com/app/wireguard/id1441195209) (free), then in StarFall tap Settings › Pairing › WireGuard › **Add the StarFall tunnel to WireGuard**, and turn the StarFall tunnel on in WireGuard (On-Demand keeps it on). Only 10.7.0.x goes through it.
3. **AI:** pick a provider and add its key in Settings.

**Setup Guide** at the top of Settings has the same steps with links.

## Features

### Phone control
- Reads the screen and its button labels, taps buttons by name, swipes, scrolls, types, long-presses, pinches and uses multi-finger gestures.
- Presses the iPhone's buttons (Home, lock, volume, Siri, screenshot) and keyboard shortcuts, and opens any installed app.
- Takes about one screenshot per screen, and skips a tap if the screen changed under it.
- Works on the phone itself once paired: no computer needed.

### Knows your apps
- **Built-in maps for 106 apps**: Apple's own apps and the most popular App Store apps (YouTube, TikTok, Instagram, Spotify, Netflix, WhatsApp, Discord, Amazon, PayPal, Venmo, Uber, DoorDash and more). Each lists the app's screens, buttons, what each button opens and step-by-step tasks.
- **Learn this app**: StarFall explores any app and maps it, never typing or tapping Send, Buy or Delete while it learns. It also learns quietly while doing your requests.
- **Learned Apps**: see, delete or export what StarFall has mapped.

### Fast commands
- **Quick commands** that run instantly without the AI: "Open Messages", "Swipe left", "Volume 30%", "Text my wife I'm on my way", "Read my screen" and many more.
- **Your own shortcuts**, with other ways of saying them, a Record button and Try it.
- **Learned shortcuts**: requests StarFall has done before repeat without the AI.

### Voice
- **Wake phrase** ("Hey StarFall" or your own) and **hands-free calls** from the Action Button or Siri, with End, Mute and Speaker in the Dynamic Island.
- **Talk back** as it works, and **Say "stop" to interrupt** while it talks.
- **Voices**: Grok voices, your own voice, offline Piper voices or Apple voices.
- **Call chimes** you can replace with your own sounds.

### Safety
- Texts, posts, purchases, payments, deposits, withdrawals and trades wait for your OK, from the Dynamic Island, by voice ("Approve") or in the app. Opening apps and typing never need it.
- StarFall never types passwords, PINs, card numbers or sign-in codes.

### More
- **AI providers**: OpenAI, Claude, Gemini, Grok, OpenRouter (including free models) and local LLMs, with fallback between them.
- **Your rules**: Skills.md and Memory.md instruction files you can import and edit; "Remember that…" by voice.
- **Chats**: past conversations, kept on your phone.
- **Usage and limits**: context, usage and spending bars, with optional daily limits.
- **Remote server**: drive StarFall from a computer on your Wi-Fi or, through a home PC or VPS, from anywhere.
- **Check for Update**, a **Setup Guide**, **Test StarFall** and a diagnostic log.

## Security and privacy

StarFall has no servers, accounts, analytics, ads or tracking. Nothing about you, your phone or what you ask is sent to the people who make StarFall.

- **Stays on your iPhone:** API keys (in the Keychain), your pairing file, settings, shortcuts, instruction files, chats, voices and logs. Deleting StarFall removes all of it.
- **Goes only where you send it:** your AI provider receives your requests and the screen text StarFall reads, using your own key. xAI receives text to speak when you use Grok voices. Apple may process voice audio when speech can't be recognized on the device.
- **Check for Update** reads this repository's `version.json` and sends nothing about you or your phone.
