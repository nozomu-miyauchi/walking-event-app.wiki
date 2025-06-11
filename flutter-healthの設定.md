# 最初に
[healthの公式サイト](https://pub.dev/packages/health) にSetUp方法が書かれているが、書き方がかなりざっくり(XCodeの設定について文字のみで軽く触れているのみ)なため、これの通りに設定したと思ってもビルドが通らない！！ということになる。
検索サイトで出てくるチュートリアル的な記事なども駆使して設定する必要があるが、実はこのhealth、破壊的変更が過去に入っており、記事を見つけたと思ってもこの変更の前のバージョンの時代に書かれてた記事ということも多々あり、正直、今はどういう流れで設定すれば使えるのかよくわからない状態になっている。

個人的にそこそこ参考にしたサイト
- https://zenn.dev/joo_hashi/articles/3a443923c7c172
- https://kazulog.fun/dev/mia-apple-healthkit-api-flutter/

# iOS

## 1. Info.plistにentriesを追加

```
<key>NSHealthShareUsageDescription</key>
<string>We will sync your data with the Apple Health app to give you better insights</string>
<key>NSHealthUpdateUsageDescription</key>
<string>We will sync your data with the Apple Health app to give you better insights</string>
```

<img width="880" alt="スクリーンショット 2025-06-11 14 41 18" src="https://github.com/user-attachments/assets/5b046685-09f7-4693-86df-0856defebc1f" />

調べてみた感じ、個人の端末に保存されたヘルスデータは、かなりパーソナルな部分の個人データであるため、ちゃんと使用用途を示す必要があるみたい。

## 2. XCodeに各種設定を行う
XCodeを起動して、「Open Existing Project」を選択
プロジェクトフォルダの中の「ios」フォルダを選択した状態で「Open」ボタンを押下

以降、TARGET RUNNERについて各種設定を行う

### General Tab
「Frameworks, Libraries, and Embedded Content」にHealthKit.frameworkとHealthKitUI.frameworkを追加

<img width="1117" alt="スクリーンショット 2025-06-11 15 24 24" src="https://github.com/user-attachments/assets/3047ce16-93be-404b-adc7-12cae6669f44" />

### Signing & Capabilities Tab
HealthKitを追加
<img width="1125" alt="スクリーンショット 2025-06-11 14 41 53" src="https://github.com/user-attachments/assets/cee07b33-93d7-4d89-badc-42b2454cd81e" />

`ios/Runner/RunnerProfile.entitlements`に、ここでの設定追加が反映されるはず
<img width="903" alt="スクリーンショット 2025-06-11 14 40 54" src="https://github.com/user-attachments/assets/4a9bfb31-269b-47ea-a047-3ad159d5db3d" />

### Build Settings Tab
Signing > Code Signing ElementsのDebugとProfileに`Runner/RunnerProfile.entitlements`を設定
これによって、「Signing & Capabilities Tab」に追加で設定した内容(healthkitを使うための設定)が反映される

<img width="1125" alt="スクリーンショット 2025-06-11 14 42 47" src="https://github.com/user-attachments/assets/a426a52b-b5e9-4290-91a0-cae68040f6d0" />

シミュレータでアプリを起動するときは基本的にDebug ModeなのでDebugにも設定しないと、シミュレータで動作確認するときにhealth関連の処理がエラーになる

### 3. Target Versionの設定
1, 2を実施した後に `flutter run` などでビルドするとターゲットのiosが古くてエラーとなることがある。
エラーメッセージに「最低限これより上のバージョンじゃないと動かない」という情報があるので、それを元に各種設定を行う

#### XCode
Minimum Deploymentを設定
<img width="1232" alt="スクリーンショット 2025-06-11 15 40 09" src="https://github.com/user-attachments/assets/68eb3b4e-a45f-437c-a6e4-4adecc2352c1" />

#### Podfile
Xcodeの設定と同じバージョンをplatformに設定
<img width="910" alt="スクリーンショット 2025-06-11 15 42 07" src="https://github.com/user-attachments/assets/a8c4c99c-93a0-4314-8182-18c2840778f2" />

### 4. 動作確認
- [ ] XCodeから直接ビルドが成功する
- [ ] `flutter run`によるビルドが成功する

上記ができていればOK

# Android
