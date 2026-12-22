# Crash＆Hop(仮名)

- ゲームクリエイトサークル所属、Unity 2Dゲーム学習用プロジェクト
- ~~2026年度 能開大学校祭向け制作~~
- ゲーム名は再考中。決まるまで「Crash＆Hop(仮名)」とフォルダー名 `CrashHop/` を使う。

## プロジェクト概要

- プロジェクト名: `unity-2d-game`
- ゲームタイトル: `Crash＆Hop`(仮名)
- 目的: ダークファンタジーの2D横スクロールアクションを制作しながら、Unity と C# の基礎を学ぶ
- 対象ユーザ: 制作者と、各自の PC で遊ぶクラスメート(約30名)
- Unityバージョン: `6000.3.12f1`

## ゲームコンセプト(2026-12-15 決定)

- 横スクロールアクション。ステージクリア型で、最初の公開版は3ステージ(太陽・月・星の宗派の聖地。順番は固定で、並びは未決定)。
- 各ステージの最後にボス戦。中ボスは検討中。
- 武器はゲーム開始前に1つ選んで戦う。最初の公開版は3種類。
- 1回のプレイは5〜10分。
- プレイヤーの記録(ベスト記録・クリア状況・プレイ履歴)を JSON ファイルで PC に保存する。

### 世界観

- 主人公は、どの宗派にも属さない名もなき戦士。宗派や舞台の歴史をたどり、この世界で何があったのかを知るために旅をする。
- 3つのステージはそれぞれ一つの宗派の聖地で、ボスはその宗派の長。
- 表現は「ややハード」(攻撃が当たったときの血しぶきと、敵の不気味な姿まで)。
- 王国の地図からステージを選ぶ。ステージに入るとその説明文が、ボス戦では二つ名つきのボス名が、ボスを倒すとその宗派に何があったかを伝える短い文章が流れる。
- 文章に頼りすぎず、舞台の雰囲気や残っている建物・物からも歴史を感じさせる。
- 物語の結末は未決定。

未決定の事項や進め方は [ToDo.md](ToDo.md) にまとめている。

## MVP(最初に作る遊べる最小版)

開発はアジャイルで進め、まず1ステージだけ遊べる MVP を作る。詳しい範囲と確定仕様は [ToDo.md](ToDo.md) の「MVP」を参照。

- 手触り: 一撃の重みと回避が大事な読み合い寄り
- 解像度: 960×540、キャラ 64×64px(PPU 64)
- 武器: 片手剣(1段振り)。攻撃と回避はスタミナを使う(ジャンプは使わない)
- ステージ: 太陽の宗派(仮称「灰陽の教団」)の聖地「焼け落ちた太陽の大聖堂」。短い一本道の先にボス部屋。死んだらステージの最初から
- 敵: 雑魚2種(遅い大振りの近接、光弾を撃つ遠距離)とボス「灰をまとう太陽の守護者」(HP が半分で第2フェーズ)
- 文章: ステージの説明文、ボス名、ボスを倒したときの文章の3つ

## 現在の実装内容

### HTML 版の試作(`playable-game.html`)

ブラウザで開くだけで遊べる試作。MVP の仕様(上記)をひととおり入れてあり、Unity 版を作る前に手触りを確かめるために使う。絵は仮素材(図形)。

### Unity 版(`Assets/`)

いまのコードは、旧コンセプト(流れてくる壁をジャンプでかわすゲーム)のときのもの。流用するもの・作り直すものはこれから仕分ける。

- `PlayerController` でプレイヤーの左右移動とジャンプを制御
- `BackGroundMover` で `SpriteRenderer` ベースのワールド空間背景をUVオフセットでスクロール表示
- `SpriteSyncMover` で `BackGroundMover` の速度と同期してオブジェクトを移動
- `WallMover` で `GameSpeedManager` に基づく一貫した壁スクロールを実装
- `WallSpawner` でランダム間隔・ランダム高さで壁をスポーン
- `Assets/Scenes/SampleScene.unity` にサンプルシーンが存在

### 分かっている不具合

詳しくはリポジトリ直下の [HANDOVER.md](../HANDOVER.md)(2026-12-08 プロジェクトデータ分析)を参照。

- 一度着地すると、空中で何度でもジャンプできる(接地判定が `OnCollisionExit2D` で減らない)
- `GameSpeedManager` が2か所にアタッチされ、片方の GameObject が `Destroy` される
- 背景の `Image` に `BackGroundMover` が付いているが `SpriteRenderer` が無く、`Start` で NullReferenceException になる
- `images2.jpg` は出典不明の画像。使い続けるなら権利の確認が必要

## ゲームの基本操作

MVP の操作(HTML 版の試作はこの操作で動く。Unity 版はまだ移動とジャンプだけ):

| 操作 | キー |
|---|---|
| 移動 | `A` / `D`、`←` / `→` |
| ジャンプ | `Space` |
| 攻撃 | `J` / `Z` |
| 回避 | `Shift` / `K` |

## プロジェクト構成

- `Assets/` - 画像、シーン、スクリプト、設定ファイル
- `Assets/Scripts/` - C#スクリプト
- `Assets/Scenes/` - Unityシーンファイル（`SampleScene.unity`）
- `Assets/Settings/` - シーンテンプレートやURP設定
- `ProjectSettings/` - Unityプロジェクトの設定
- `Packages/` - Unityパッケージ定義
- `ToDo.md` - 方針・コンセプト・未決定事項・やること
- `playable-game.html` - HTML 版の試作(ブラウザで遊べる)

## 起動方法

HTML 版の試作は、`playable-game.html` をブラウザで開く。

Unity 版:

1. Unity Hub で `CrashHop/` フォルダーをプロジェクトとして開く
2. `Assets/Scenes/SampleScene.unity` を開く
3. エディタ上部の `Play` ボタンを押す
4. `←` / `→` キーと `Space` キーで操作する

## スクリプトと学習ポイント

- `Assets/Scripts/PlayerController.cs`
  - `Rigidbody2D` を使った物理移動（`FixedUpdate` で速度を反映）
  - 矢印キー・`A/D` キーで左右移動（`Input.GetKey`）と `Space` キーでジャンプ（`Input.GetKeyDown(KeyCode.Space)`）
  - `jumpPower` は `[SerializeField]` で調整可能
  - 接地判定を `OnCollisionEnter2D` / `OnCollisionStay2D` / `OnCollisionExit2D` で扱い、`isGrounded` を更新
  - `SpriteRenderer.flipX` で左右向きを反転

- `Assets/Scripts/BackGroundMover.cs`
  - `SpriteRenderer` ベースのワールド空間背景に変更
  - `SpriteRenderer` のマテリアルを複製して共有マテリアルを汚さずにUVオフセットを適用
  - `sortingLayerName` と `sortingOrder` を設定可能にしてUIとの混在を回避

- `Assets/Scripts/SpriteSyncMover.cs`
  - `BackGroundMover.OffsetSpeed` を直接参照して同期移動
  - リフレクションを廃止し、速度取得を安定化

### 初心者向けの学習ポイント

- `Assets/Scripts/` を開いて、どのスクリプトがプレイヤー操作に使われているか確認する
- `SampleScene.unity` のオブジェクトを選択し、Inspector でコンポーネントを眺める
- `PlayerController` の `jumpPower` や `xSpeed` を変更して挙動を試す
- `BackGroundMover` の `m_offsetSpeed` を変更してスクロール速度を調整する
- Unity の基本用語（`GameObject`、`Component`、`Prefab`、`Scene`、`Inspector` など）も合わせて学ぶと理解が深まる

## 今後の予定

[ToDo.md](ToDo.md) の「MVP を作る順番」と「やること」を参照。大まかな順番は次のとおり。

1. HTML 版の試作を遊び、よかった点・物足りない点をメモする
2. Unity 側に解像度 960×540・PPU 64・Pixel Perfect Camera を設定する
3. 上記の不具合を直し、武器1つ・敵1体で移動・ジャンプ・攻撃・回避・当たり判定が動く最小版を作る
4. 1ステージ分(雑魚2種・ボス1体・文章3つ・タイトルとクリア / ゲームオーバー画面)を作る
5. クラスメートに遊んでもらって確かめ、公開版の範囲(残り2ステージ・武器3種・マップ画面・記録の保存など)を決め直す
