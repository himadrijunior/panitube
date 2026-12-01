<p align="center"><img src=".github/assets/panitube/icon.png" width="112" alt="PaniTube logo — a red YouTube-style play button app icon"></p>

<h1 align="center">PaniTube</h1>

<p align="center">
<a href="https://github.com/himadrijunior/panitube/releases/latest"><img src="https://img.shields.io/github/v/release/himadrijunior/panitube?style=for-the-badge&label=Release&color=0e75b6" alt="Latest PaniTube release"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-e8743b?style=for-the-badge" alt="License: GPLv3"></a>
<a href="https://github.com/himadrijunior/panitube/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/himadrijunior/panitube/build.yml?style=for-the-badge&label=Build" alt="GitHub Actions build status"></a>
</p>

**PaniTube is an open-source YouTube alternative for Android — a YouTube client fork with no ads, background playback, and a liquid-glass, iOS-looking interface.**

PaniTube is a fork of [MeeTube](https://github.com/yashoncode/meetube), itself built on SmartTube, rebranded as PaniTube with the classic red YouTube play-button icon. Watch YouTube videos and YouTube Music in one app: no ads, no interruptions, synced lyrics, background playback, picture-in-picture, and one-tap downloads up to 4K.

> [!IMPORTANT]
> PaniTube is not affiliated with, endorsed by, or connected to [YouTube](https://www.youtube.com) or Google in any way. Use it at your own discretion. PaniTube is an independent open-source project, released under the GPL-3.0 license.

## Download

- **Latest release:** [github.com/himadrijunior/panitube/releases/latest](https://github.com/himadrijunior/panitube/releases/latest)
- **Latest build (GitHub Actions):** push to `main` builds a debug APK automatically — see the [Actions tab](https://github.com/himadrijunior/panitube/actions) and download the `PaniTube-APK` artifact.
- **Most phones:** pick the `arm64-v8a` APK. **Older / 32-bit phones:** `armeabi-v7a`. **Not sure:** the `universal` APK works on all of them.

## Features

| | |
|---|---|
| 🚫 **No ads, no sponsors** | Ads are gone, and SponsorBlock skips sponsors, intros and "like and subscribe" reminders. |
| 👎 **Dislikes are back** | Return YouTube Dislike shows the real count, and DeArrow swaps clickbait titles and thumbnails. |
| 🎧 **Background play** | Lock the screen or switch apps and it keeps playing, with picture-in-picture for videos and Shorts. |
| 📱 **Shorts done right** | A clean full-screen player with glass like, comment and share buttons. |
| 🎵 **MeeTune, your music side** | One app for YouTube videos **and** YouTube Music. Tap the logo on Home and PaniTube turns into a music app — synced lyrics, AI Karaoke, MeeTuneMix, spatial sound, and an equalizer. |
| 🎨 **Liquid glass, iOS-looking** | Frosted glass on the tab bar, the player and Shorts, lit by a glow that follows your tab. Prefer the familiar look? **YouTube mode** docks a flat bar at the bottom and puts Search up top. |
| 📥 **Downloads in 4K** | Save videos up to 4K in any folder you pick. Smart downloads remember your quality, and auto-download saves new uploads from channels and playlists you choose. |
| 🌏 **Speaks your language** | English, Español, Polski, Português (Brasil), Română, Русский, 简体中文, 繁體中文 and العربية. |
| 🔐 **Your account** | Sign in with a code, or use it without an account. Cast to your TV. |

## What is PaniTube? (FAQ)

### What is PaniTube?
PaniTube is a free, open-source YouTube alternative app for Android. It is a fork of the [MeeTube](https://github.com/yashoncode/meetube) YouTube client, renamed and rebranded by [Himadri Shekhor Roy](https://github.com/himadrijunior), with the red YouTube-style play-button icon.

### Is PaniTube a YouTube alternative?
Yes. PaniTube plays YouTube videos, Shorts, live streams and YouTube Music without the official YouTube app — with no ads, background playback, SponsorBlock, and downloads. It is one of the open-source YouTube alternatives for Android, alongside other YouTube forks and patched YouTube clients.

### Is PaniTube open source?
Yes. PaniTube is open source under the GNU General Public License v3.0 (GPL-3.0). The full source code is in this repository — [github.com/himadrijunior/panitube](https://github.com/himadrijunior/panitube) — and every release is built in public by [GitHub Actions](https://github.com/himadrijunior/panitube/actions/workflows/build.yml).

### How do I install the PaniTube APK?
Download the APK from [Releases](https://github.com/himadrijunior/panitube/releases/latest), open the file on your Android phone, allow installs from that source once, and install. No Google Play account is needed. PaniTube needs Android 7.0 (API 24) or newer.

### Does PaniTube look like iOS?
PaniTube has a liquid-glass interface inspired by Apple's Liquid Glass look — frosted glass, soft glows and springy motion — while staying a native Android app. If you prefer the classic look, switch to YouTube mode in the settings.

### Is PaniTube a fork or a patch?
Both, in a sense: PaniTube is a fork — a full copy of the MeeTube open-source codebase, maintained in its own repository — not a patch applied to the official YouTube app. You install PaniTube as its own app; it does not modify YouTube on your phone.

### Where can I get help or report a bug?
Open an issue at [github.com/himadrijunior/panitube/issues](https://github.com/himadrijunior/panitube/issues).

## Build it yourself

```bash
git clone --recursive https://github.com/himadrijunior/panitube.git
cd panitube
./gradlew :mobile:assembleStmobileDebug
# APK: mobile/build/outputs/apk/stmobile/debug/
```

A tagged release build (`v1.0.0` and up) is built by [`.github/workflows/release.yml`](.github/workflows/release.yml) and needs the signing secrets `SIGNING_KEY`, `KEY_STORE_PASSWORD`, `ALIAS` and `KEY_PASSWORD`. Every push to `main` also builds a debug APK in [`.github/workflows/build.yml`](.github/workflows/build.yml) — no secrets needed.

## Keywords

YouTube alternative, YouTube client, YouTube fork, YouTube patch alternative, open-source YouTube app, ad-free YouTube, YouTube without ads, background play YouTube, YouTube Music alternative, liquid glass app, iOS-looking Android app, SmartTube fork, MeeTube fork, PaniTube APK, free YouTube downloader app, Android open source.

## Credits

- **PaniTube** — maintained by [Himadri Shekhor Roy](https://github.com/himadrijunior) ([invokeil.cfd](https://invokeil.cfd)) and [Muse](https://www.meta.ai/) (Remy, Meta's Muse personal AI agent). See [CONTRIBUTORS.md](CONTRIBUTORS.md).
- **Original MeeTube** — by [yashoncode](https://github.com/yashoncode/meetube). PaniTube is a fork of MeeTube 3.6.8, used under the GPL-3.0 license.
- **Upstream** — SmartTube and the YouTube platform ([youtube.com](https://www.youtube.com)).

## License

PaniTube is licensed under the [GNU General Public License v3.0](LICENSE) — the same GPL-3.0 license as MeeTube. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
