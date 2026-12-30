<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img src="assets/banner-light.png" alt="o!ca" width="420">
  </picture>
</p>

<p align="center">
  <b>日本語</b> · <a href="README.en-US.md">English</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <b>osu!Collector のコレクションを、まとめて osu! に導入する。</b><br>
  足りない譜面の取得からコレクション作成までを一括で行う、Windows 向けの非公式ツールです。
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/syuuga101/oca?style=flat-square&color=2dd4bf">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows11&logoColor=white">
  <img alt="Unofficial" src="https://img.shields.io/badge/osu!-非公式-ff66ab?style=flat-square">
</p>

> [!WARNING]
> 開発初期のツールです。実機での確認が済んでいない項目があります。使う前に下の「未検証事項」を読んでください。

## できること

- **自分で保存した collection.db を読み込む** — osu!Collector から保存したファイルをそのまま使います。ログインや API 連携は一切不要です。
- **足りない譜面だけをまとめて取得** — 持っている譜面は数えず、通信量をプレビューしてから一括ダウンロードします。
- **stable と lazer の両方に対応** — stable は collection.db に直接追加、lazer はセットアップウィザード用の取り込みフォルダを用意します。
- **近い順位のプレイヤーからコレクションを作成** — 自分の前後の順位のベスト譜面を集めます。
- **コレクションの修復** — 今のコレクションにあるのに手元にない譜面だけを探して補います。
- **入力ファイルは読み取り専用** — collection.db を書き換えることはありません。

## ダウンロード

[**Releases はこちら →**](../../releases)

| 種類 | ファイル | 内容 |
| --- | --- | --- |
| インストーラー版 | `o-ca-setup-<version>.exe` | スタートメニュー・デスクトップにショートカットを作成。ユーザーごと／全ユーザーを選択可能 |
| ポータブル版 | `o-ca-portable-v<version>.zip` | 展開して `o-ca.exe` を実行するだけ。設定・キャッシュは同じフォルダ内の `data` に保存 |

> [!NOTE]
> どちらも未署名のため、初回起動時に Windows SmartScreen の警告が出ることがあります。「詳細情報」→「実行」で起動できます。

アンインストールしても `ドキュメント\o!ca` やキャッシュは削除されません。画像・譜面ファイルはディスクに残さず、残るのは計算結果のキャッシュのみです（歯車メニューの「キャッシュ」から削除可能）。

## 使い方

共通の流れ: 起動 →「DBを開く」で collection.db を選ぶ（ドラッグ＆ドロップ可）→ 取り込むコレクションとクライアントを選ぶ → プレビューで件数・通信量を確認 →「一括インストール」。

<details>
<summary><b>stable</b></summary>

1. osu! を**終了**しておく（起動中は collection.db を書き換えません）。
2. 設定画面で osu! のフォルダと Songs フォルダを確認する。
3. 実行すると、検証済みの .osz を Songs に置き、collection.db に不足分だけを追加します（既存の順番・名前・項目は保持。反映前に `collection.db.bak-日時` を作成）。
4. 次回 osu! を起動すると譜面が取り込まれます。戻したいときは結果画面の「バックアップから復元」。

</details>

<details>
<summary><b>lazer</b></summary>

lazer の内部データには書き込みません。実行すると `ドキュメント\o!ca\import` に素材を用意します（`Songs\<セット>\...` に .osz を展開済み、空の `Skins` と `Data\r`、`collection.db`、空の `osu!.name.cfg`）。

1. lazer で 設定 → セットアップウィザード →「以前のosu!からのインポート」を開く。
2. インポート元に `ドキュメント\o!ca\import` を指定する（結果画面の「パスをコピー」が使えます）。
3. 「Beatmaps」と「Collections」にチェックを入れて取り込む（Scores / Skins は不要）。
4. 展開できなかったセットがある場合のみ `osz` フォルダが作られます。その .osz を lazer のウィンドウへドラッグ＆ドロップしてください。

所持判定と修復での lazer のコレクション読み取りは、同梱の `o-ca-realm.exe` で lazer の `client.realm` を**読み取り専用**で読んで行います。読めない場合は自動で `files` フォルダの読み取り専用走査に切り替わります（この場合、修復での lazer のコレクション読み取りはできません）。

</details>

<details>
<summary><b>近い順位のプレイヤーから作る</b></summary>

自分の前後の順位のプレイヤーのベスト譜面を集めてコレクションにします（ブラウザでの osu! ログイン／認可が一度必要）。osu! API のランキングは世界・国別とも 1 万位までしか取れないため、世界 1 万位より下のときは自分の国のランキングで前後を探します。

</details>

<details>
<summary><b>修復</b></summary>

「コレクションを修復」は、いまのコレクションにあるのに手元に無い譜面を探して補います。コレクションの名前・順番・内容は書き換えません。

</details>

## 取得元と表記

| 用途 | 取得元 |
| --- | --- |
| MD5 → セットID の検索 | Hinamizawa ミラー、Mino（catboy.best）、Datenshi（osu.datenshi.pw） |
| 譜面（.osz）の取得 | Hinamizawa ミラー、Mino。個人用 API キーがある場合のみ BeatConnect（キーは OS の資格情報ストアに保存） |

取得元が落ちている場合は自動で次の取得元へ切り替えます（429/503 は Retry-After を尊重）。

osu! は ppy Pty Ltd の商標です。本アプリは非公式で、ppy・各ミラー・osu!Collector とは無関係です。譜面の著作権は各制作者・権利者に帰属します。

## 注意（osu!Collector のDBを使う場合）

利用者自身が osu!Collector から保存したファイルを開いてください。他人のファイルや、規約で再配布が認められていないものを使わないでください。形式が collection.db でない場合（.osdb など）は読み込めません。

<details>
<summary>未検証事項（クリックで展開）</summary>

実機確認が済んでいない項目です。

1. collection.db を新規作成するときの version 値（現在 `20250107`）。既存 DB がある場合はそのまま保持します。
2. 各ミラーの応答形式: Hinamizawa / Mino / Datenshi の MD5 検索 URL と JSON 形状、BeatConnect の URL・認証ヘッダ。解析は寛容に作ってありますが実応答では未確認です。
3. lazer の所持判定（`files` フォルダの読み取り専用走査）の実機確認。lazer の Realm 読み取りは実機未確認です。
4. lazer のセットアップウィザード取り込みの最小構成: collection.db と空の `osu!.name.cfg` だけで stable 未導入 PC でも認識されるか。
5. stable の .osz 取り込み: Songs に置いた .osz が次回起動時に取り込まれる挙動の実機確認。
6. windows-sys の API 呼び出し（AppUserModelID の設定など）は Windows 実機でビルド・動作確認していません。
7. インストーラー版での旧バージョンの自動削除は、現状のインストーラー設定に組み込まれているか未確認です。
8. ポータブル版 zip・インストーラー版それぞれの実機での動作確認は未実施です。
9. GUI 全体の見た目・操作、日本語表示（システムフォント依存）は実機未確認です。

</details>

## 今後の予定

- [ ] 好み判定の精度向上（共有データベースを使ったおすすめの強化）
- [ ] 持っていない譜面を含めた「似た譜面」の候補表示
- [ ] 譜面タグの投票・集計表示
- [ ] 設定・好み判定データの他端末との同期
- [ ] ライトテーマの作り込み
- [ ] 有料プラン（上記の一部機能を含む拡張機能）

## ライセンス表記

- アイコン用フォント `MSym.ttf`（Material Symbols のサブセット、Apache License 2.0 相当）を同梱しています。
- lazer の `client.realm` の読み取りに [Realm .NET](https://github.com/realm/realm-dotnet)（Apache License 2.0）を使っています。
- pp と★の計算に [rosu-pp](https://github.com/MaxOhn/rosu-pp)（MIT）を使っています。

## バグ報告・不具合

アプリ内の設定画面から送信できるログ（`o-ca.log`）を添えて、このリポジトリの [Issues](../../issues) でお知らせください。

---

<p align="center">
  <a href="../../releases">Releases</a> · <a href="../../issues">Issues</a>
</p>
