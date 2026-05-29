# C++ UIシステム設計・実装ポートフォリオ

## 概要

ゲーム制作で使用するUIシステムを、C++で設計・実装しています。

HUD、HPバー、数字表示、スキルスロット、リザルト表示、選択式UIなどを扱うためのUI基盤を作成しています。  
現在は開発途中ですが、単にUIを表示するだけではなく、Canvasによる管理、UIObjectの階層構造、コンポーネントによる機能分離、UI演出、選択処理、将来的なJSON化までを見据えて設計しています。

今回の制作で特に重視しているのは、UIの種類ごとに専用クラスへ処理を増やしていくのではなく、描画・座標・選択・演出・アニメーションなどの機能をコンポーネントとして分離し、必要な機能を組み合わせてUIを構築できるようにすることです。

一方で、HPバーや数字表示のように複数のパーツを持つUIは、専用のUIObjectとしてまとめています。  
これは機能を専用クラスに閉じ込めるためではなく、背景、ゲージ、枠、数字スロットなどの構成を外側から隠し、1つのUIとして扱いやすくするためです。

汎用的な振る舞いはコンポーネントとして再利用し、複数のパーツを持つUIは複合UIObjectとしてまとめることで、UIを組み合わせで構築できる設計を目指しています。

---

## 制作状況

現在、このUIシステムは開発途中です。

すでに実装している部分と、設計を整理しながら改良している部分があります。  
完成済みの機能だけでなく、開発途中で見つかった課題や、今後改善する予定の部分も含めてポートフォリオとしてまとめています。

ゲーム制作では、最初から完成形の設計を作るのではなく、実装しながら問題点を見つけ、必要に応じて構造を見直していくことも重要だと考えています。

---

## 担当・作成している主なファイル

以下は、自分が作成・整理しているUI関連の主なファイルです。

```text
BarUIObject.cpp / .h
Canvas.cpp / .h
HPBarUIObject.cpp / .h
NumberDisplayUIObject.cpp / .h
NumberSlotUIObject.cpp / .h
ResultUI.cpp / .h
SkillSlotUIObject.cpp / .h
SpriteComponent.cpp / .h

UIAnimationComponentBase.cpp / .h
UIAnimationUtil.h
UIButtonSelectableComponent.cpp / .h
UIColorAnimationComponent.cpp / .h
UIMoveAnimationComponent.cpp / .h
UIScaleAnimationComponent.cpp / .h

UIEffectClip.cpp / .h
UIEffectCommand.cpp / .h
UIEffectComponent.cpp / .h
UIEffectID.h
UIPlayAnimationCommand.cpp / .h
UIPlaySECommand.cpp / .h

UIFollowComponent.cpp / .h
UISelectableComponent.cpp / .h
UISelectorComponent.cpp / .h
UISystem.cpp / .h
UITransform.cpp / .h
UIObfect.cpp / .h
```

---

## システム全体の構成

UIシステムは、主に以下のような構成で作っています。

```text
UISystem
  └ Canvas
      └ UIObject
          ├ SpriteComponent
          ├ UITransform
          ├ UIEffectComponent
          ├ UISelectableComponent
          └ UIAnimationComponent
```

### 各クラスの主な役割

| クラス | 役割 |
|---|---|
| `UISystem` | 複数のCanvasを管理するUI全体の入口 |
| `Canvas` | UIObjectの所有、更新、描画、削除を管理 |
| `UIObject` | UIの基本単位。子UIやコンポーネントを持つ |
| `SpriteComponent` | UI画像の描画を担当 |
| `UITransform` | UIの位置、スケール、座標変換を担当 |
| `UIEffectComponent` | UI演出の管理と再生を担当 |
| `UIAnimationComponentBase` | UIアニメーションの共通処理を担当 |
| `UISelectableComponent` | 選択可能なUIの共通処理を担当 |
| `UISelectorComponent` | 複数の選択項目を管理 |

UIを1つの大きなクラスで処理するのではなく、役割ごとに分けています。  
例えば、画像を描画する処理は `SpriteComponent`、位置やスケールは `UITransform`、選択状態は `UISelectableComponent`、演出は `UIEffectComponent` が担当します。

このように分けることで、UIの種類が増えても、必要な機能をコンポーネントとして追加しやすくしています。

---

## 設計で重視した点

### 1. 専用クラスの量産ではなく、機能の組み合わせでUIを作る

このUIシステムでは、UIの種類ごとにすべての処理を専用クラスへ書くのではなく、描画、座標、選択、演出、アニメーションといった機能をコンポーネントとして分離することを意識しています。

例えば、画像を描画する処理は `SpriteComponent`、位置やスケールは `UITransform`、選択状態は `UISelectableComponent`、演出は `UIEffectComponent`、拡大縮小や移動などのアニメーションは各種 `UIAnimationComponent` が担当します。

このように分けることで、ボタン、リザルト表示、HPバーなど、異なるUIでも同じ機能を再利用できます。  
例えば、選択時に拡大する処理はボタン専用に書くのではなく、`UIScaleAnimationComponent` として分けることで、他のUIにも使い回せるようにしています。

ただし、専用UIObjectを作らないという方針ではありません。  
HPバーや数字表示のように複数の子UIを組み合わせる必要があるものは、専用のUIObjectとしてまとめています。

これは、UIごとの処理をすべて専用クラスに押し込むためではなく、背景、ゲージ、枠、数字スロットなどの構成を外側から隠し、1つのUIとして扱いやすくするためです。

つまり、汎用的な振る舞いはコンポーネントとして分離し、複数のパーツをまとめる必要があるUIだけ専用UIObjectとして作る、という方針で設計しています。

---

### 2. UIをCanvasで管理する

UIをシーン側で直接持つのではなく、Canvasに登録して管理する形にしています。

```text
UISystem
  ├ HUD Canvas
  ├ Menu Canvas
  ├ Overlay Canvas
  ├ WorldPersistent Canvas
  └ WorldEffect Canvas
```

HUD、メニュー、オーバーレイ、ワールド空間UIなどをCanvasごとに分けることで、用途ごとにUIを整理しやすくしています。

また、CanvasではUIの更新中にUIを追加・削除しても安全に扱えるように、追加・削除の要求を一度ためてから反映する設計にしています。

```text
Update中
  └ 追加・削除要求を一時保存

Update後
  └ まとめて反映
```

これにより、メニューの切り替えやUIの動的生成を行う場合でも、更新中の配列操作による問題を避けやすくしています。

---

### 3. UIObjectを基本単位にする

`UIObject` は、UIの基本単位です。

単体で画像を表示するだけではなく、子UIやコンポーネントを持てるようにしています。  
そのため、HPバーや数字表示のような複数のパーツで構成されるUIも、外からは1つのUIとして扱えます。

例えばHPバーは、内部では以下のような構造になります。

```text
PlayerHUDHPBarUI
  ├ background
  ├ healthBar
  ├ shieldBar
  ├ armorBar
  └ frame
```

数字表示UIも、内部では複数の桁を子UIとして持ちます。

```text
NumberDisplayUIObject
  ├ NumberSlot 0
  ├ NumberSlot 1
  ├ NumberSlot 2
  └ NumberSlot 3
```

このような複合UIを専用UIObjectとしてまとめることで、ゲーム側は内部の細かい構成を意識せずに扱えます。  
一方で、描画、座標、演出、選択などの汎用的な処理はコンポーネント側に分けているため、専用UIObjectが必要以上に大きくなりすぎないようにしています。

---

### 4. 機能をコンポーネントとして分離する

UI本体にすべての処理を書くのではなく、機能ごとにコンポーネントとして分けています。

```text
描画            → SpriteComponent
座標            → UITransform
選択            → UISelectableComponent
演出            → UIEffectComponent
アニメーション  → UIScaleAnimationComponent / UIMoveAnimationComponent / UIColorAnimationComponent
```

この形にすることで、UIごとに必要な機能だけを追加できます。  
例えば、表示だけのUIには選択コンポーネントを付けず、ボタンには選択コンポーネントと演出コンポーネントを付ける、というように使い分けることができます。

また、同じコンポーネントを複数のUIで使い回せるため、似た処理を各UIクラスに何度も書かずに済みます。

---

## 実装しているUI

### HPバーUI

HPバーは、単純な1本のゲージではなく、複数の値を扱えるように設計しています。

現在想定している値は以下です。

- HP
- シールド
- アーマー
- オーバーヘルス

それぞれの値を割合に変換し、バーの横幅を変えることで表示します。

```text
現在値 / 最大値
  ↓
割合を計算
  ↓
UIのスケールを変更
```

プレイヤー用HPバーと敵用HPバーで、できるだけ同じ考え方を使えるようにしています。

---

### 数字表示UI

スコアや残り時間などを表示するために、数字表示UIを作成しています。

```text
NumberDisplayUIObject
  └ NumberSlotUIObject
        └ 0〜9の数字画像
```

各スロットは0〜9の数字画像を持ち、表示したい数字だけを表示します。  
この方式は少しオブジェクト数が増えますが、桁数や間隔を制御しやすく、実装も分かりやすいという利点があります。

また、先頭の0は非表示にして、自然な表示になるようにしています。

```text
0025 ではなく 25 と表示する
```

---

### スキルスロットUI

スキルスロットUIは、アイコン、クールダウン表示、枠を分けて作っています。

```text
SkillSlotUIObject
  ├ icon
  ├ cooldownGauge
  └ frame
```

パーツを分けることで、アイコンだけ差し替えたり、クールダウン表示だけ変更したりできるようにしています。

---

### リザルトUI

リザルトUIでは、勝利・敗北の表示を切り替えられるようにしています。

```cpp
ShowVictory();
ShowDefeat();
Hide();
```

ゲーム側は勝敗の状態だけを渡し、表示内容の切り替えはUI側で行う形にしています。

---

## UIアニメーション設計

UIのアニメーションは、UIObjectに直接書かず、専用のコンポーネントとして分けています。

| コンポーネント | 内容 |
|---|---|
| `UIScaleAnimationComponent` | UIの拡大・縮小 |
| `UIMoveAnimationComponent` | UIの移動 |
| `UIColorAnimationComponent` | UIの色変更 |

これらは共通の基底クラス `UIAnimationComponentBase` を継承しています。

```text
UIAnimationComponentBase
  ├ UIScaleAnimationComponent
  ├ UIMoveAnimationComponent
  └ UIColorAnimationComponent
```

基底クラス側では、以下の共通処理を持たせています。

- 再生中かどうか
- 経過時間
- 再生時間
- ループ設定
- 進行度の計算
- イージング関数

派生クラス側では、「スケールを変える」「位置を変える」「色を変える」といった具体的な処理だけを書くようにしています。

この設計により、アニメーションの種類を増やす場合でも、時間管理や進行度計算を毎回書かずに済むようにしています。

---

## イージングと補間

補間やイージングの処理は `UIAnimationUtil` にまとめています。

```cpp
Lerp()
EaseOutQuad()
EaseInOutQuad()
```

アニメーション処理の中に直接イージングの計算を書くのではなく、Utilityとして分けることで、今後イージングの種類を増やしやすくしています。

将来的にJSONから演出を読み込む場合は、以下のように文字列で指定し、C++側で対応する関数に変換する形を想定しています。

```json
{
  "easing": "EaseOutQuad"
}
```

---

## UI演出システム

### UIEffectComponent

`UIEffectComponent` は、UIの演出を管理するためのコンポーネントです。

選択時、選択解除時、決定時、キャンセル時などの演出をIDで登録し、必要なタイミングで再生できるようにしています。

```text
UIEffectComponent
  ├ SelectEnter
  ├ SelectExit
  ├ Decide
  ├ Cancel
  ├ Show
  └ Hide
```

選択処理側は、実際にどのアニメーションを再生するかを知らなくても、

```cpp
Play(UIEffectIDs::SelectEnter);
```

のように呼ぶだけで済むようにすることを目指しています。

---

### UIEffectClip

`UIEffectClip` は、複数のアニメーションやSEをまとめて再生するためのクラスです。

例えば、ボタン選択時の演出では以下のような処理を1つの演出としてまとめられます。

```text
少し拡大する
色を変える
SEを鳴らす
```

```text
SelectEnter Clip
  ├ Scale Animation
  ├ Color Animation
  └ SE
```

これにより、UI側は複数の処理を個別に呼ぶ必要がなくなります。

---

### UIEffectCommand

将来的にJSONから演出を読み込むことを考え、`UIEffectCommand` という仕組みも試しています。

これは、演出を「命令」として扱うためのものです。

```text
UIEffectCommand
  ├ アニメーションを再生するCommand
  ├ SEを再生するCommand
  └ 今後追加する演出Command
```

現在はまだ整理中ですが、最終的には以下のような形にしたいと考えています。

```text
UIEffectLibrary
  └ UIEffectPreset
        ├ UIPlayScaleCommand
        ├ UIPlayColorCommand
        └ UIPlaySECommand
```

`UIEffectClip` は短期的に動かしやすい方法、  
`UIEffectCommand` はJSON化や再利用を考えたときに扱いやすい方法として、それぞれの利点を比較しながら設計しています。

---

## 選択UIシステム

### UISelectorComponent

`UISelectorComponent` は、複数の選択可能なUIを管理するコンポーネントです。

主な機能は以下です。

- 選択項目の追加
- 次の項目へ移動
- 前の項目へ移動
- 現在の項目を決定
- 現在の項目の値を変更

```text
UISelectorComponent
  ├ UISelectableComponent
  ├ UISelectableComponent
  └ UISelectableComponent
```

選択対象のリスト管理は `UISelectorComponent`、  
選択されたときの反応は `UISelectableComponent` 側で担当するように分けています。

---

### UISelectableComponent

`UISelectableComponent` は、選択可能なUIに付けるコンポーネントです。

以下のような処理を担当します。

- 選択状態の保持
- 選択されたときの処理
- 選択解除されたときの処理
- 決定されたときの処理
- 値を変更されたときの処理

さらに `UIEffectComponent` と組み合わせることで、操作と演出を分けて扱えるようにしています。

```text
選択されたら SelectEnter 演出
選択解除されたら SelectExit 演出
決定されたら Decide 演出
```

---

### UIButtonSelectableComponent

`UIButtonSelectableComponent` は、ボタン用の選択コンポーネントです。

通常の `UISelectableComponent` を継承し、ボタンに必要な演出や決定処理を追加することを想定しています。

```text
UISelectableComponent
  └ UIButtonSelectableComponent
```

この形にすることで、ボタン、スライダー、チェック項目などを同じ選択システムの上で扱えるようにしたいと考えています。

---

## ScreenSpace UI と WorldSpace UI

このUIシステムでは、画面上に固定表示するUIと、ワールド上の対象に追従するUIを分けて考えています。

| 種類 | 用途 |
|---|---|
| ScreenSpace UI | HUD、メニュー、リザルトなど |
| WorldSpace UI | 敵HPバー、ターゲット表示など |

WorldSpace UIでは、`UIFollowComponent` を使って、敵などのGameObjectにUIを追従させることを想定しています。

```text
Enemy
  └ WorldSpace HPBar UI が追従
```

また、WorldSpace UIでは、3D座標をカメラのView / Projection行列で変換し、画面上のUI座標として扱うようにしています。

---

## JSONによるデータ駆動への拡張

このUIシステムでは、将来的にJSONからUIや演出を生成できるようにする予定です。

UIの位置、サイズ、画像パス、演出内容をすべてC++コードに直接書くと、調整のたびにコードを変更する必要があります。  
そのため、見た目や演出に関する情報は、できるだけ外部データに寄せたいと考えています。

例えばHPバーは、JSON上では以下のように定義する想定です。

```json
{
  "type": "PlayerHUDHPBar",
  "name": "PlayerHP",
  "canvas": "HUD",
  "position": [50, 50, 0],
  "width": 512,
  "height": 64
}
```

数字表示UIは以下のような形を想定しています。

```json
{
  "type": "ScreenNumberDisplay",
  "name": "ScoreText",
  "canvas": "HUD",
  "slotCount": 6,
  "slotWidth": 32,
  "slotHeight": 48,
  "spacing": 2,
  "position": [40, 40, 0]
}
```

演出についても、将来的には以下のように書けるようにしたいと考えています。

```json
{
  "id": "SelectEnter",
  "commands": [
    {
      "type": "scale",
      "from": [1.0, 1.0, 1.0],
      "to": [1.1, 1.1, 1.0],
      "duration": 0.15,
      "easing": "EaseOutQuad"
    },
    {
      "type": "se",
      "sound": "UI_Select"
    }
  ]
}
```

ただし、JSON側にすべての子UIを細かく書くのではなく、HPバーや数字表示のような複合UIはC++側で内部構造を作る方針です。

```text
JSON側
  PlayerHUDHPBar として1つ定義

C++側
  background / bar / frame などを内部生成
```

この形にすることで、JSONが複雑になりすぎず、使う側も分かりやすくなると考えています。

---

## 今回の制作でのAIの活用について

この制作では、設計を整理するためにChatGPTも活用しています。

使い方としては、コードをそのまま作らせるのではなく、自分の考えている設計や実装方針を言語化し、それに対して別の視点や問題点を確認するために使っています。

AIに答えを出してもらうというより、自分の考えを説明し、返ってきた意見に対してさらに疑問を出しながら、設計を一緒に整理していくような使い方をしています。

例えば、演出システムでは `UIEffectClip` 方式と `UIEffectCommand` 方式のどちらがよいかを一度で決めたのではなく、それぞれの利点や問題点を会話の中で整理しながら、自分の現在の実装や今後のJSON化に合う形を考えました。

このように、AIを「答えを出してもらうためのもの」としてではなく、自分で考えるための壁打ち相手として活用しています。  
対話を通して、自分が何に迷っているのか、どこが曖昧なのか、どの判断に理由が必要なのかを整理しながら制作を進めています。

また、AIの回答には誤りが含まれる可能性があるため、内容をそのまま正解として扱うのではなく、自分のコードやエンジン構造に合っているかを確認しながら取り入れるようにしています。

設計相談や学習過程の一部を確認できるように、以下にChatGPTプロジェクトのリンクを掲載します。

### この制作で使用したChatGPTプロジェクト
https://chatgpt.com/g/g-p-69a187c1a9b08191b304025de60e0e00-3nian-qian-qi-zhi-zuo/project


## 勉強でのAIの活用について。

また、AIは制作だけでなく、新しい分野を学ぶ際の壁打ち相手としても活用しています。

私は新しいことを学ぶとき、まず「何が分からないのか」「どこで直感とズレているのか」「なぜその考え方や定義が必要なのか」を言語化することを意識しています。  
単に答えを覚えるのではなく、自分の中で納得できる考え方にたどり着けるように、疑問を細かく分解しながら学習しています。

AIは、その過程を補助するためのツールとして使っています。  
具体的には、自分の考えを整理するための壁打ち相手として使ったり、考え方の矛盾や曖昧な部分を見つけるために使ったりしています。  
AIに答えを出してもらうのではなく、自分で理解にたどり着くために、質問の仕方や考え方を整理する目的で使っています。

一方で、AIの回答には誤りが含まれる可能性があるため、内容をそのまま鵜呑みにはしないようにしています。  
自分の中である程度理解できたと思った後は、信頼できる教科書や資料を読み、自分が考えてきた内容や結論が本当に正しいのかを確認するようにしています。

このように、AIを「答えを得るためのもの」ではなく、「設計を整理し、自分の理解を深めるための補助ツール」として使うことを意識しています。

設計相談や学習過程の一部を確認できるように、以下にChatGPTプロジェクトのリンクを掲載します。

### 学習プロジェクト例

- フーリエ・ラプラス変換
https://chatgpt.com/g/g-p-6a0d0c8f8c248191a078d117b41f73fe-hurierahurasubian-huan/project

- 代数：
https://chatgpt.com/g/g-p-691fb9798a2c819183e4c7a0489c3306-dai-shu/project

- 虚数の疑問：
https://chatgpt.com/g/g-p-6a16614d07588191ad3cdbbed5944973-xu-shu-noyi-wen/project

- イプシロンデルタ周りの疑問：
https://chatgpt.com/g/g-p-69d521456e348191ac5d83bb429669ff-ihusironterutazhou-rinoyi-wen/project

---

## 現在の課題

現在は開発途中のため、まだ整理が必要な部分があります。

- `UIEffectClip` と `UIEffectCommand` の役割分担
- JSONから読み込んだ演出をどう実行するか
- UIObjectの子UI描画順の整理
- Canvasごとの描画順制御
- UIの名前検索・ID検索
- WorldSpace Canvas と ScreenSpace Canvas の分離
- アニメーション終了時のコールバック
- 演出の遅延実行や順番再生
- UI削除時のSelector側ポインタ管理

途中段階なので、すべてが完成しているわけではありません。  
ただ、実装しながら問題点を見つけ、必要に応じて設計を見直す形で進めています。

---

## 工夫した点

### 汎用コンポーネントと複合UIObjectを分けた

このUIシステムでは、すべてを専用クラスで作るのではなく、汎用的な振る舞いはコンポーネントとして分けています。

例えば、描画、座標、選択、演出、アニメーションといった処理は、特定のUI専用ではなく、複数のUIで使い回せるようにしています。

一方で、HPバーや数字表示のように複数の子UIを持つものは、専用のUIObjectとしてまとめています。  
これは、背景、ゲージ、枠、数字スロットなどを外側で毎回組み立てるのを避け、1つのUIとして扱いやすくするためです。

このように、汎用的な機能はコンポーネントとして再利用し、まとまった構造を持つUIは複合UIObjectとして扱うことで、UIを組み合わせで構築できるようにしています。

### 複合UIを1つのUIとして扱えるようにした

HPバーや数字表示のように、内部的には複数の子UIを持つものでも、外部からは1つのUIとして扱えるようにしました。  
これにより、ゲーム側のコードが細かいUI構造を意識しなくて済むようにしています。

### UI演出をUI本体から分離した

選択時の拡大、色変更、SE再生などをUI本体に直接書かず、EffectやAnimationとして分けました。  
同じ演出を複数のUIで使い回しやすくするためです。

### ScreenSpaceとWorldSpaceを分けて考えた

HUDやメニューのような画面固定UIと、敵HPバーのようなワールド追従UIを分けて設計しています。  
同じUIObjectの仕組みを使いながら、Transform側で座標の扱いを変える形にしています。

### 将来的なJSON化を前提にした

現時点ではすべてがJSON化されているわけではありませんが、UIの構造や演出データを外部ファイル化できるように、責務を分けながら作っています。

### 設計の途中経過も記録している

開発途中で出てきた問題点や、別案との比較も残しています。  
特に演出システムでは、短期的に動かしやすい形と、将来的に拡張しやすい形のバランスを考えながら整理しています。

---

## 今後の実装予定

今後は以下の部分を進める予定です。

- JSONからUIを生成する仕組み
- JSONから演出を読み込む `UIEffectLibrary`
- `UIEffectPreset` と `UIEffectCommand` の整理
- UIObjectの名前検索・ID検索
- Canvasごとの描画順制御
- UI演出の遅延再生・順番再生
- アニメーション完了時のコールバック
- UI削除時のSelector管理
- UI調整をしやすくするためのホットリロード対応

---

## まとめ

このUIシステムはまだ開発途中ですが、最初からすべてをシーン側に直接書くのではなく、UIを管理しやすくするための基盤として設計しています。

特に意識している点は以下です。

```text
UIをCanvasで管理する
UIObjectを基本単位にする
汎用的な機能はComponentとして分離する
複数のパーツを持つUIは複合UIObjectとしてまとめる
演出はEffectとして分離する
将来的にJSONからUIや演出を作れるようにする
AIを設計整理やレビュー補助として活用する
```

制作を通して、C++でのUI実装だけでなく、クラスの責務分担や、後から拡張しやすい設計について学びながら開発しています。
