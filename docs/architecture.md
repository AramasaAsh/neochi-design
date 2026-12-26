# アーキテクチャ

[← README](../README.md)

## 全体の構成

サーバーは持たず、すべて端末の中で完結します。

```mermaid
flowchart TB
    subgraph App["Neochi"]
        UI["画面（SwiftUI）"]
        Trip["TripController<br>乗車の状態と見張り"]
        Alarm["AlarmService<br>通知とアラーム"]
        Purchase["PurchaseService<br>買い切りの購入"]
        Store["StationStore<br>駅の検索"]
        Data[("駅データ<br>約1万件")]
        Saved[("UserDefaults<br>乗車・設定")]
    end
    subgraph OS["iOS"]
        CL["Core Location<br>CLMonitor"]
        AK["AlarmKit"]
        UN["User Notifications"]
        SK["StoreKit 2"]
    end
    UI --> Trip
    UI --> Store
    UI --> Purchase
    Store --> Data
    Trip <--> Saved
    Trip <--> CL
    Trip --> Alarm
    Alarm --> AK
    Alarm --> UN
    Purchase <--> SK
```

| 部品 | 役割 |
|---|---|
| `TripController` | 乗車ひとつ分の状態を持ち、条件の登録、イベントの受け取り、解除をまとめる |
| `AlarmService` | 鳴らし方だけを知っている。AlarmKit が使えないときの代わりもここで決める |
| `StationStore` | 同梱の駅データを読み込み、漢字・かな・ローマ字で検索する |
| `PurchaseService` | 購入、復元、返金の反映 |

## セットから到着まで

アプリが終了していても動くのは、見張りの条件を OS が持っているためです。アプリの中でタイマーや GPS を動かし続けているわけではありません。

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant App as Neochi
    participant Disk as 保存領域
    participant CL as CLMonitor
    participant AK as AlarmKit
    User->>App: 駅を選んでセット
    App->>App: 許可と、駅までの距離を確認
    opt 予備タイマーあり
        App->>AK: 指定時刻のアラームを予約
    end
    App->>Disk: 乗車を保存
    App->>CL: 2km と 800m の円を登録
    Note over App: アプリは終了してもよい
    CL->>App: 2km の円に入った（バックグラウンドで起動）
    App->>Disk: 乗車を読み戻す
    App->>User: 「そろそろ着きます」の通知
    CL->>App: 800m の円に入った
    App->>AK: 予備タイマーを取り消し
    App->>AK: 到着アラームを鳴らす
    AK->>User: アラーム（マナーモードでも鳴る）
```

**「保存してから登録する」順番が重要です。** 登録した直後にイベントが届くことがあり、先に登録すると、まだ乗車がないものとしてイベントを捨ててしまいます。`CLMonitor` は同じ状態を二度は知らせないので、そのまま鳴らなくなります。

## 状態の進み方

```mermaid
stateDiagram-v2
    [*] --> 未セット
    未セット --> 見張り中: セット
    見張り中 --> 手前通知済み: 2km の円に入る
    見張り中 --> 到着: 800m の円に入る
    手前通知済み --> 到着: 800m の円に入る
    到着 --> 未セット: 起きた
    見張り中 --> 未セット: やめる
    手前通知済み --> 未セット: やめる
```

- 速い電車や判定の遅れで手前のイベントが来なくても、到着だけで鳴らします。
- 同じイベントが二度来ても、二度は鳴らしません。
- 状態の遷移は「状態とイベントを受け取り、次にすることを返す」処理として OS の API から切り離しています。`CLMonitor` や AlarmKit がなくてもテストできます。

## うまくいかないときの動き

| 起きること | 動き |
|---|---|
| AlarmKit が許可されていない | 通知で代わりに知らせる（マナーモードでは音が出ない） |
| 位置情報が「使用中のみ」 | 黙ってセットせず、起こせない場合があることを伝えて選んでもらう |
| すでに降りる駅の近くにいる | 警告する。環状線などで承知のうえなら、一度離れてから近づいたときに鳴らす |
| 地下で位置が取れない | 予備タイマーが指定時刻に鳴る |
| 前の乗車のイベントが遅れて届く | 識別子に付けた乗車ごとの印が合わないので無視する |
| オフラインで起動した | 駅データは同梱、購入状態は端末に控えがあるので動く |

## プライバシー

位置情報は、近づいたことの判定に端末の中で使うだけです。開発者のサーバーは存在せず、解析や広告の SDK も入れていません。
