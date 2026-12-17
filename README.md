# TripCast — 旅行計画・天気変化通知アプリ

旅行先の天気や大気質を確認し、旅行日程を管理できるAndroid向けアプリです。旅行計画の登録時に取得した天気情報と、その後に取得した天気情報を比較し、変化があった場合にユーザーへ通知する機能を備えています。

## 開発背景・目的

旅行の計画を立てた後に天気が変わると、服装や持ち物、観光先などを再検討する必要があります。複数の旅行日の天気を利用者自身が繰り返し調べる負担を減らすため、旅行予定と天気情報をまとめて管理し、変化を自動的に通知する仕組みをチームで開発しました。

## 主な機能

- 旅行先の選択、旅行日程の登録・確認・削除
- 日付ごとの天気情報、大気質の表示
- 希望する天気条件に基づく旅行先の推薦
- カレンダーへの旅行予定表示・外部カレンダー連携
- Firebase Firestoreを利用した旅行データの保存・取得
- 旅行登録時の天気情報と再取得した情報の比較
- Firebase Cloud Messaging（FCM）による天気変化通知

## 使用技術

| 分類 | 技術 |
| --- | --- |
| Android開発 | Kotlin、Jetpack Compose、Material 3 |
| アプリ構成 | ViewModel、Kotlin Coroutines、Navigation Compose |
| API通信 | OkHttp、Gson、REST API |
| バックエンド | Python、FastAPI、Uvicorn |
| 外部API | OpenWeather API |
| データ保存・通知 | Firebase Cloud Firestore、Firebase Cloud Messaging、Firebase Admin SDK |
| 自動処理 | Python schedule |
| 開発・実行環境 | Android Studio、Gradle、Docker、GitHub |

## システム構成

```mermaid
flowchart TD
    U["Android アプリ"] -->|都市・日付・条件| API["Weather API Backend / FastAPI"]
    API --> W["OpenWeather API"]
    W --> API
    API --> U
    U -->|旅行日程・保存時の天気・端末トークン| F[("Firebase Firestore")]
    F --> P["Python 天気監視処理"]
    P -->|対象都市・日付の天気を再取得| API
    API --> P
    P --> C{"保存時と異なるか"}
    C -->|Yes| M["Firebase Cloud Messaging"]
    M -->|変化通知| U
    C -->|No| END["通知なし"]
```

## 担当範囲 — イ・ジュンヒョク

- Firebase Firestoreによる旅行予定・日別天気情報の保存、取得、削除
- AndroidアプリにおけるFirebase連携と旅行データの画面反映
- FCM端末トークンの取得・登録、Android側の通知受信処理
- Pythonによる天気情報の定期取得・比較・変更時の通知処理
- Weather API Backendへの天気監視モジュールの追加
- Firebaseの初期検証からアプリ・サーバー間連携への統合

## 工夫した点・課題解決

### 旅行日程に紐づく天気変化の検出

単に天気情報を定期表示するのではなく、旅行登録時に都市・旅行期間・日別の天気情報を保存し、同じ都市・日付の情報を再取得して比較する仕組みとしました。保存時の天気と異なる場合のみ通知を送るため、利用者が旅行予定を見直すきっかけを提供できます。

### ユーザー単位の旅行データ管理

Firestoreのデータ構成を `users/{userToken}/trips/{tripId}` とし、旅行予定を端末のFCMトークンに対応付けて保存・取得・削除できるようにしました。通知する際にも該当端末のトークンを利用します。

### アプリとサーバーの連携

アプリ側の旅行データをサーバーのPython監視処理で取得し、Weather APIから情報を再取得してFCM通知を送る構成を実装しました。アプリを開いて手動で確認することに依存しない通知を目指しました。

現在のコードには動作確認を短時間で行うためのテスト用監視間隔（アプリ側リポジトリのPythonスクリプトでは1分、天気APIサーバーでは10秒）が設定されています。運用時の監視間隔は別途調整する想定です。

## リポジトリ構成

| リポジトリ | 役割 |
| --- | --- |
| [TripCast](https://github.com/Mobile-Programming-Team1/TripCast) | Androidアプリ・天気監視処理 |
| [weather-api-backend](https://github.com/Mobile-Programming-Team1/weather-api-backend/blob/main/README.ja.md) | 天気・大気質・都市・推薦API、天気監視処理 |
| [Firebase](https://github.com/Mobile-Programming-Team1/Firebase/blob/feat/firebase/README.md) | Firestoreとローカル通知の初期実装 |
| [tripcast-server](https://github.com/Mobile-Programming-Team1/tripcast-server) | チームで開発した旅行日程管理・監視用の別バックエンド |

## 主な実装ファイル

- `app/src/main/java/com/example/tripcast/firebase/TripSaver.kt`：旅行データの保存・取得・削除
- `app/src/main/java/com/example/tripcast/firebaseservice.kt`：FCMトークン登録・通知受信
- `app/src/main/java/com/example/tripcast/viewmodel/MyTripViewModel.kt`：旅行データとUIの連携
- `app/src/main/java/com/example/tripcast/ui/screens/`：旅行計画・天気表示などの画面
- `weather_checker.py`：天気情報の再取得・比較・通知処理

## 起動方法

Android Studioでプロジェクトを開き、Gradleの依存関係を同期します。Firebaseプロジェクト、Android側の設定、Weather API Backendの接続先を用意してアプリを実行してください。

サーバー側の実行手順は [Weather API BackendのREADME](https://github.com/Mobile-Programming-Team1/weather-api-backend/blob/main/README.ja.md) を参照してください。秘密鍵や認証情報はリポジトリに含めず、安全な方法で設定してください。

> 天気APIでは取得可能な期間を超える日付について前年の気象データを利用する処理が含まれます。提供される情報はすべてが実際の将来予報であるとは限りません。
