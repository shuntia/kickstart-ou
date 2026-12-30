# Kickstart UTAU!

こちらのアプリは、UTAU音源制作Wikiの[テスト音源を作ってみよう](https://w.atwiki.jp/vbmaker/pages/43.html)を基準とし、これ一つで自分の音源が歌える状態までもっていく完全ガイドです。
パソコンの操作等に不慣れな方も簡単に使用できるようになっています。
配布されているバージョンでは自動原音設定機能が同梱されていますので、収録できれば原音設定せずともある程度歌う状態にできます。

使用するには[このリンク](https://github.com/shuntia/kickstart-ou/releases)から一番最新のものをダウンロードして実行してください。
「WindowsによってPCが保護されました」と出た場合は「詳細情報」→「実行」で実行できます。

現在はWindowsのみ対応しています。(理論上MacOSとLinuxいけるはずなんですが、動作未確認です)

まいこさん(@maiko3tattun)によるHello UTAU World!関連データは本人から許諾を得た上で同梱しております。
再配布が禁止されているデータを含むため、アプリ本体の**再配布は禁止**されています。

不具合・要望がある場合はissueを作成するかshuntia@shuntia.netにメールしていただけるとありがたいです。(DiscordでshuntiaにDMを送ってくださってもOKです)

## 開発者へ

本ソフトウェアはMIT OR Apache-2.0ですが、バイナリは再配布禁止です。
ビルドしたい場合は`cargo build --no-default-features`にするか、<https://bowlroll.net/file/318744>からzipファイルをダウンロードし、リポジトリのルートに置いて`cargo build`をしてください。
自分でビルドした場合は自動原音設定はトークンが無い限り機能しません。

## English

Kickstart UTAU is a Japanese-language desktop guide for beginners who want to create their first UTAU voicebank.

It walks you through installing OpenUtau, RecStar and vLabeler, recording your voice, adjusting the timing of each recording and packaging your voicebank.

The Windows release also includes a tool that generates a first draft of the timing file (`oto.ini`).

You can download the latest Windows beta from [Releases](https://github.com/shuntia/kickstart-ou/releases).

The UI and instructions are currently only available in Japanese.

The release binary includes non-redistributable data by @maiko3tattun.
The codebase itself is MIT OR Apache-2.0 but please note that the release binary is **NOT redistributable**.

The codebase WILL NOT compile as is, unless you add `--no-default-features` because a normal `cargo build` expects a zip file from [here](https://bowlroll.net/file/318744) at the repo root.
Otoini auto-oto will not work without a token.
