# MusashiGB プロジェクト

English below.

**性格悪く、正確に。**

ゲームボーイの魅力を、そのままに。細部までこだわったエミュレーション。

プラグイン方式を採用したゲームボーイ / ゲームボーイカラー エミュレータ「MusashiGB」と、その関連ツール群です。

## 用途別ガイド

### ゲームをプレイする（Windows 10 / 11）

* [MusashiGB のダウンロード](https://github.com/se1naxx/MusashiGB#%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)：エミュレータ本体。通常のゲームならこれだけで遊べます。
* [etc_Plug-in のダウンロード](https://github.com/se1naxx/etc_Plug-in/releases)：追加プラグイン。GBメモリカートリッジ、コロコロカービィ、桃太郎コレクション2など、特殊なカートリッジを遊ぶ場合に必要です。

初めて使う方は[MusashiGB のダウンロード ](https://github.com/se1naxx/MusashiGB#%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)と[etc_Plug-in の使い方 ](https://github.com/se1naxx/etc_Plug-in#%E4%BD%BF%E3%81%84%E6%96%B9)をご覧ください。

### ROMを吸い出す

* GBxCart RW v1.3 → チビ
* CheapDumperJP / MusashiRipper → ムサシダンパー

どちらも etc_Plug-in で提供されているプラグインです。

### GBメモリカートリッジに書き込む

* ムッピー（etc_Plug-in のプラグイン）

### 本物のゲームボーイと、赤外線で手紙をやり取りする（開発中）

エミュレータの中のゲームと本物のゲームボーイを、自作の赤外線の回路でつないで、KISS MAIL の手紙をやり取りできました（2026-12-23、ロボットポンコッツ）。

* **ホタル**：パソコンの側。MusashiGB のプラグインです → [説明書](https://github.com/se1naxx/etc_Plug-in/blob/main/plugins/hotaru/README.md)
* **ハチ**：機械の側。自分で組み立てる回路と、Arduino Uno のプログラムです → [MusashiIR](https://github.com/se1naxx/MusashiIR)

**ホタルは、ドッグランから出てきました。** [etc_Plug-in の配布（v1.3.0 から）](https://github.com/se1naxx/etc_Plug-in/releases) に入っています。2026-12-24 に差し替えた MusashiGB 0.9.0a と一緒に使ってください。

### 吸い出し機を自作する

* [MusashiRipper](https://github.com/se1naxx/MusashiRipper)：自作の吸い出し機で動作するファームウェアです。
* 作成した吸い出し機は、etc_Plug-in の「ムサシダンパー」から利用できます。

### もっと詳しく知りたい方へ

エミュレーションの仕組みや再現精度については、[MusashiGB-reports](https://github.com/se1naxx/MusashiGB-reports) / [MusashiGB-Puppy](https://github.com/se1naxx/MusashiGB-Puppy) をご覧ください。

## ご利用にあたって

本プロジェクトにゲームデータ（ROM）は含まれていません。ゲームを遊ぶには、お手持ちのカートリッジから吸い出したROMをご用意ください。

カートリッジの吸い出し・書き込み機能は、ご自身が所有するカートリッジに対してのみご使用ください。

---

# MusashiGB Project

*Honest to the hardware's quirks.*

Experience the Game Boy as it was meant to be, with emulation that pays attention to every detail.

MusashiGB is a plugin-based emulator for the Game Boy and Game Boy Color, accompanied by a suite of related tools.

## Getting Started

### Playing Games (Windows 10 / 11)

- [MusashiGB Download](https://github.com/se1naxx/MusashiGB/releases): The emulator itself. Most games can be played with just this download.
- [etc_Plug-in Download](https://github.com/se1naxx/etc_Plug-in/releases): Additional plugins for special cartridges, including GB Memory cartridges, Korokoro Kirby, and Momotaro Collection 2.

If you're new to MusashiGB, start with the [Downloading MusashiGB](https://github.com/se1naxx/MusashiGB/releases) and [Using etc_Plug-in](https://github.com/se1naxx/etc_Plug-in#how-to-install) guides.

### Dumping Cartridge ROMs

- GBxCart RW v1.3 → Chibi
- CheapDumperJP / MusashiRipper → MusashiDumper

Both are plugins included in etc_Plug-in.

### Writing to GB Memory Cartridges

- Muppi (a plugin for etc_Plug-in)

### Exchanging Letters with a Real Game Boy by Infrared (in development)

A game running inside the emulator and a real Game Boy exchanged KISS MAIL letters, linked by a homemade infrared circuit (December 23, 2026, with Robot Ponkottsu).

- **Hotaru**: the PC side, a plugin for MusashiGB → [Manual](https://github.com/se1naxx/etc_Plug-in/blob/main/plugins/hotaru/README_EN.md)
- **Hachi**: the hardware side, a circuit you build yourself and a sketch for the Arduino Uno → [MusashiIR](https://github.com/se1naxx/MusashiIR)

**Hotaru is back from the dog park.** It is included in the [etc_Plug-in releases (v1.3.0 and later)](https://github.com/se1naxx/etc_Plug-in/releases). Use it with the MusashiGB 0.9.0a download replaced on December 24, 2026.

### Building Your Own Cartridge Dumper

- [MusashiRipper](https://github.com/se1naxx/MusashiRipper): Firmware for building and operating your own cartridge dumper.
- Once built, your dumper can be used through the MusashiDumper plugin in etc_Plug-in.

### Technical Details and Research

For more information about the emulator's inner workings and emulation accuracy, see [MusashiGB-reports](https://github.com/se1naxx/MusashiGB-reports) and [MusashiGB-Puppy](https://github.com/se1naxx/MusashiGB-Puppy).

## Important Notes

This project does not include game ROMs. To play games, you'll need ROM files dumped from your own cartridges.

Cartridge dumping and writing features should only be used with cartridges you personally own.
