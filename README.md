<img src="images/icon.png" width="96" alt="Neochi のアイコン">

# Neochi — 寝過ごし防止アラーム（設計資料）

電車で寝てしまっても、降りる駅の手前で起こす iPhone アプリです。企画から設計、実装、App Store での公開までを個人で行っています。

**[App Store で見る](https://apps.apple.com/jp/app/id6848890308)** ／ [製品ページ](https://blacklagunastudio.com/neochi/) ／ [プライバシーポリシー](https://blacklagunastudio.com/neochi/privacy/)

> このリポジトリは、ソースコードを非公開にしているアプリの**設計と判断の過程**をまとめたものです。コードは含みません。

<p>
<img src="images/screenshot-1.png" width="23%" alt="降りる駅を選ぶ画面">
<img src="images/screenshot-2.png" width="23%" alt="見張り中の画面">
<img src="images/screenshot-3.png" width="23%" alt="駅に近づいたときの画面">
<img src="images/screenshot-4.png" width="23%" alt="ひらがなで駅を検索している画面">
</p>

## 何をするアプリか

降りる駅を選んで「セットして寝る」を押すと、アプリを閉じていても 2 段階で起こします。

1. 駅の約 2km 手前で通知
2. 駅の約 800m 手前でアラーム（マナーモードでも鳴る）

地下鉄など位置が取りにくい区間のために、指定した時刻に鳴る予備タイマーも付けられます。

## 技術的に難しいところ

使う人は寝ているので、失敗に気づいて操作し直すことができません。そのため、次の 3 点を中心に設計しました。

| 課題 | 取った方法 | 詳細 |
|---|---|---|
| アプリが終了していても動く | 見張りの条件を OS に預け、円に入ったら起動してもらう。状態は保存しておき、起動時に復元する | [アーキテクチャ](docs/architecture.md) |
| 電車は速く、位置の判定は遅れる | 判定の遅れを見込んで距離を決め、位置に頼らない予備タイマーも用意する | [設計判断](docs/decisions.md) |
| OS から届く「円に入った」が正しいとは限らない | セット直後の知らせだけ位置を測り直し、誤りなら登録し直す | [不具合の調査記録](docs/case-study-false-alarm.md) |

## 構成

| 項目 | 内容 |
|---|---|
| 対象 | iPhone / iOS 26 以上 |
| 言語・UI | Swift 6（Swift Concurrency）/ SwiftUI |
| 位置の見張り | Core Location（`CLMonitor`） |
| アラーム | AlarmKit、使えないときは User Notifications |
| 課金 | StoreKit 2（買い切り） |
| 駅データ | 国土数値情報を加工した約 1 万件をアプリに同梱 |
| テスト | XCTest 30 件、位置シミュレーション |
| サーバー・外部ライブラリ | なし |

## 資料

- [アーキテクチャ](docs/architecture.md)：全体の構成、処理の流れ、状態の進み方
- [設計判断](docs/decisions.md)：何を選び、何を捨てたか
- [不具合の調査記録](docs/case-study-false-alarm.md)：駅から 1.2km 離れているのに、すぐ鳴ってしまう
- [テスト](docs/testing.md)：電車に乗らずに確かめる方法と、その限界
- [Android 版の設計](docs/android.md)：同じ方式をそのまま移植できない理由（設計段階）

## 開発の進め方

実装とレビューには AI コーディングツール（Claude Code）を使っています。

## 出典と権利

- 駅データ：「国土数値情報（鉄道データ）」（国土交通省）を加工して作成。[出典](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N02-2025.html)
- このリポジトリの文章と画像の著作権は作者にあります。閲覧は自由ですが、転載や再利用はご遠慮ください。

---

**English summary** — Neochi is an iPhone app that wakes you before your train stop, even when the app is closed. It uses `CLMonitor` for on-device geofencing and AlarmKit for alarms that ring in Silent mode, with no server and no third-party libraries. The source code is private; this repository documents the architecture, design decisions, a debugging case study, and the plan for an Android version (in Japanese).
