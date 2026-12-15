# RO_AX（Auxiliary Extension）　v0.2.3

RO向けの非公式Windowsツールです。本体にリアルタイム配信とDB管理を追加しました。ゲーム情報・MSG・スキルディレイは、通信のDB保存を待たずに新着データを受け取れます。

## 本体と基本拡張パック

Windows x64 用です。フルパック・基本拡張パックは旧版を含むため、導入後に本体を v0.2.3 に、ゲーム情報プラグインを v0.2.2 に更新してください。本体は機能が同じなので、どちらか一方を選んでください。両方にボーダーレス化が付属します。

| 配布物 | 内容・条件 | ダウンロード |
|---|---|---|
| 本体・ランタイム同梱版 | 初めての方におすすめ。展開して起動できます。 | [ZIP・47.9 MB](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.3/RO_AX-initial-win-x64.zip) |
| 本体・軽量版 | .NET 10 Desktop Runtime（x64）が必要です。 | [ZIP・599.2 KB](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.3/RO_AX-initial-lite-win-x64.zip) |
| フルパック・ランタイム同梱版 | ランタイム同梱の本体と全15プラグイン。userdata は空です。 | [ZIP・48.6 MB](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-full-win-x64.zip) |
| フルパック・軽量版 | 軽量版の本体と全15プラグイン。.NET 10 Desktop Runtime（x64）が必要です。userdata は空です。 | [ZIP・1.3 MB](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-full-lite-win-x64.zip) |
| 基本拡張プラグイン | 通信取得、ゲーム情報、メモリ解析、クライアントデータ取得、ゲームデータ更新、計算の6種類。本体は別途必要です。 | [ZIP・447.7 KB](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-basic-plugins.zip) |

[.NET 10（Microsoft）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) · [プラグイン開発キット](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.3/RO_AX-PluginSDK.zip) · [本体・SDKのSHA-256一覧](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.3/SHA256SUMS.txt)

旧版から更新する場合は RO_AX を終了し、userdata をバックアップしてください。本体を v0.2.3 に、ゲーム情報プラグインを v0.2.2 に更新してください。

追加する ZIP を展開し、中の plugins フォルダーを RO_AX.exe と同じ場所にコピーして統合します。既存の plugins と userdata は削除しないでください。

通信取得は通信内容を、MSGウィンドウ記録は会話などを userdata に保存します。保存先の取り扱いにご注意ください。

## 基本拡張パックに含まれる機能

各プラグインには本体が必要です。基本拡張に含まれる6種類も個別に入手できます。疑似オーバーレイだけでは表示内容はありません。

| ダウンロード | 機能 | 必須プラグイン | 任意連携・補足 |
|---|---|---|---|
| [通信取得](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-PacketMonitorPlugin.zip) | 通常版の通信を取得・記録 | なし | — |
| [ゲーム情報](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.2/RO_AX-GameInfoPlugin.zip) | 所持品・マップ・討伐履歴・統計 | 通信取得 | メモリ解析、クライアントデータ取得、ゲームデータ更新 |
| [メモリ解析](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-MemoryAnalysisPlugin.zip) | 対応クライアントのHPなどを取得 | なし | — |
| [クライアントデータ取得](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-ClientDataPlugin.zip) | ROの素材を読み込む | なし | — |
| [ゲームデータ更新](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-GameDataPlugin.zip) | アイテム情報・マップ画像を更新 | クライアントデータ取得（同梱キーを使用） | — |
| [計算（テスト版）](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-CalculationPlugin.zip) | 状態異常の時間を推定 | なし | スキルディレイから利用 |

## 追加機能と本体付属のプラグイン

| ダウンロード | 機能 | 必須プラグイン | 任意連携・補足 |
|---|---|---|---|
| [疑似オーバーレイ](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-OverlayPlugin.zip) | RO画面に情報を重ねる共通機能 | なし | Basic Skinはクライアントデータ取得が必要 |
| [全角・半角表示](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-InputWidthPlugin.zip) | 入力モードを画面に表示 | 疑似オーバーレイ | — |
| [経験値時給](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-ExperienceRatePlugin.zip) | Base・Jobの時給を画面に表示 | 通信取得、ゲーム情報、疑似オーバーレイ | — |
| [MSGウィンドウ記録](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-MessageLogPlugin.zip) | 会話やシステムメッセージを記録 | 通信取得 | ゲーム情報、クライアントデータ取得、ゲームデータ更新 |
| [スキルディレイ（テスト版）](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-SkillDelayPlugin.zip) | ディレイ・バフの残り時間を表示 | 通信取得 または 通信取得 Ver2 | 画面上への表示は疑似オーバーレイが必要。計算、メモリ解析、クライアントデータ取得と連携 |
| [通信取得 Ver2（試験版）](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-PacketCapture2Plugin.zip) | 別系統で通信を記録 | なし | スキルディレイで選択可。ゲーム情報・MSGには通常版が必要 |
| [タスクバー非表示](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-HideTaskbarPlugin.zip) | タスクバーの表示を切り替える | なし | — |
| [左クリック連続](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-RapidClickPlugin.zip) | ROが前面の間に左クリックを連続入力 | なし | 状態表示は疑似オーバーレイ |
| [ボーダーレス化](https://github.com/RO-AX/ro-ax-downloads/releases/download/v0.2.0/RO_AX-BorderlessPlugin.zip) | ウィンドウ枠を外して表示 | なし | 本体に同梱 |

## 使い方

1. ZIPをフォルダーに展開し、`RO_AX.exe` を起動します。
2. 管理画面の「機能・設定」でボーダーレス化とROの表示先モニターを設定します。
3. 管理画面を閉じた場合は、通知領域のRO_AXアイコンから開き直せます。

設定はEXEと同じフォルダーの `userdata` に保存されます。

## 利用条件

RO_AXの実行・利用を許可します。権利者の事前の許可なく、配布ファイルを改変したり再配布したりすることはできません。紹介する場合は、この配布ページへのリンクをご利用ください。同梱する第三者コンポーネントには、それぞれのライセンスが適用されます。

ソースコードは非公開です。本ツールは、ガンホー・オンライン・エンターテイメント株式会社およびGravityの公式製品ではありません。