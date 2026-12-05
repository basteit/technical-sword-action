# ケラウノス紹介サイト

[公開サイト](https://basteit.github.io/technical-sword-action/)

公開する静的ファイルは `dist/` にあります。ローカルでは `dist/index.html` をブラウザで開けます。

## タイトル画面の確認

[確認ページ](https://basteit.github.io/technical-sword-action/title-preview/?v=dim4)に、部屋を暗くしてロゴの通常発光を微弱にしたタイトルの12秒・無音動画と、登場直後／通常時の静止画を掲載しています。映像は1280×720・30fpsのH.264 MP4です。動画と画像は版ごとのファイル名にして、前回のキャッシュと区別しています。

ゲーム内では `EggTitleRoomProfile` の画面矩形、ロゴの発光、登場時の強調、部屋の光を調整します。`EggTitlePreviewCapture` はPlayModeの通常GameViewを固定の時間刻みで直接撮影します。撮影用カメラへの切り替えやCanvasの描画方式の変更は行いません。照明座標は `EggRoomLightingCoordinates` がUIメッシュのUV1へ格納し、Overlay描画や拡大時の座標ずれを防ぎます。

## 試遊版の更新

UnityでWindows試遊版をビルドし、既存の `Tools/Build/Package-Prototype.ps1` でZIPを作成します。起動確認後、変更点と既知の問題を記したUTF-8のテキストを用意して公開します。

```powershell
./Tools/Build/Publish-Playtest.ps1 -ZipPath '<検証済みZIPのパス>' -Tag 'playtest-<日付と版>' -NotesFile '<更新内容のパス>'
```

添付名は毎回 `Keraunos-Windows.zip` になります。サイトのボタンはGitHubの最新Releaseへ接続します。公開済みタグは再利用せず、新しいタグで履歴を残します。`-WhatIf` でZIPの識別情報を確認してから公開処理を止められます。

同じビルドのZIPを保持したまま公開用パッケージを作る場合は、`Package-Prototype.ps1 -OutputLabel pages`を指定します。公開用のZIPから展開したフォルダでも`Smoke-Player.ps1`を実行してから公開します。

2026-12-05版はPractice／Battle、大きな斬撃を飛ばす必殺技、DualSenseの操作表示、遠距離敵の被弾表示を含みます。公開メモは`docs/playtest/releases/playtest-20261205-special-slash.md`です。

同日のBGM・向き修正版は、森をタイトル、ロックを戦闘のBGMへ割り当て、必殺技後の人物の反転を修正しています。公開メモは`docs/playtest/releases/playtest-20261205-music-facing-fix.md`です。

同日の追加更新では、モード選択のEscでタイトルへ戻り、必殺技の発動開始からモーション終了まで無敵になります。公開メモは`docs/playtest/releases/playtest-20261205-menu-special-invincible.md`です。

同日の試遊フィードバック修正版は、被弾時の音響、遠距離敵の射撃不発と予兆、ボスの予兆時間、練習の切替・終了とUI説明、カーソル表示、Windows初期フルスクリーンを調整しています。公開メモは`docs/playtest/releases/playtest-20261205-feedback-polish.md`、提案・保留の対応表は`docs/planning/playtest-feedback-20261205.md`です。

## サイトの更新

このリポジトリ内でサイトの変更をコミットし、公開用ブランチへ反映します。

```powershell
$siteCommit = git subtree split --quiet --prefix=sites/keraunos/dist HEAD
git push origin "${siteCommit}:refs/heads/gh-pages"
```

GitHub Pagesの公開元は `gh-pages` のルートです。

## 掲載素材

- `assets/key-visual.png` は提供画像 `20261106.png` の同一コピーです。
- `assets/logo.svg` はこのチャットで作成した仮タイトルロゴです。
- 戦闘映像は2026-10-25に採用された撮影用の演出サンプルです。
- 街並みはこのチャットで使用した世界観コンセプトのラフです。
