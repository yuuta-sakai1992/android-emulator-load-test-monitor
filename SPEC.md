# Androidエミュレータ耐久テストツール 仕様書

> この仕様書は、リポジトリ内のコードを実際に読み、コードから逆起こし（リバーススペック）で作成したものである。記述には出典（ファイル名と行番号）を付け、コードから確かめられない事項は推測で埋めず「UNKNOWN」と明記した。
>
> 作成日: 2026-12-03
> 対象リポジトリ: `android-emulator-load-test-monitor`（`app_load_test_monitor.ahk` / `run_load_test.bat` / `mode_config.example.ini` / `README.md`）
> 注: 本書の行番号は上記リポジトリのファイルに基づく。

---

# 第1部 振る舞い仕様（利用者から見た仕様）

## 1. 概要

本ツールは、Androidエミュレータ（BlueStacks）の長時間耐久負荷テストを無人で継続するための自動監視・復旧ツールである。2つのプログラムが終了コードで連携する構成を取る（`README.md`:14-16）。

- バッチファイル `run_load_test.bat` がエミュレータと監視スクリプトを起動し、監視スクリプトの終了コードに応じて再起動や後始末を行う。
- AutoHotkeyスクリプト `app_load_test_monitor.ahk` が画面監視・異常検知・エビデンス保存・レポート生成・外部通知を担う。

テスト対象アプリの名称・パッケージ名はコード内に記載がなく、アイコン画像と開始ボタンの画像認識によって汎用的に扱われている（`app_load_test_monitor.ahk`:264-360）。対象アプリは、BlueStacks上で稼働する利用者の自作アプリである（2026-12-03 本人申告）。名称・パッケージ名は未提示のため、その点は **UNKNOWN** のままである。

## 2. 起動と初期化

1. `run_load_test.bat` を実行すると、管理者権限でなければ自動で昇格再起動する（`run_load_test.bat`:6-11）。その後、自身を最小化状態で再起動する（`run_load_test.bat`:13-16）。
2. バッチは残存するAutoHotkeyプロセスを強制終了してから（`run_load_test.bat`:36-39）、BlueStacksを指定インスタンスで起動し（`run_load_test.bat`:41-44、既定インスタンス名 `Pie64` は `run_load_test.bat`:20）、5秒待って監視スクリプトを引数 `auto_start` 付きで同期実行する（`run_load_test.bat`:46-50）。
3. 監視スクリプト側も管理者権限でなければ昇格再起動する（`app_load_test_monitor.ahk`:7-19）。プロセス優先度は High に設定される（`app_load_test_monitor.ahk`:22）。
4. 設定ファイル `mode_config.ini` が存在すれば設定を読み込む。手動起動（引数なし）の場合は安全のためモード2（常時点灯）で開始し、バッチ経由（`auto_start`）の場合は前回のモードを引き継ぐ（`app_load_test_monitor.ahk`:229-233）。INIが破損している場合はデフォルト値で起動する（`app_load_test_monitor.ahk`:234-235）。
5. 起動後、監視GUI（タイトル「アプリケーション耐久負荷テスト 監視エビデンス」）が表示され（`app_load_test_monitor.ahk`:242-243）、アプリ自動起動シーケンスが始まる。

## 3. テストアプリの自動起動

監視スクリプトは以下の手順でテストを開始する（`app_load_test_monitor.ahk`:264-360）。

1. エミュレータのホーム画面でアプリアイコン（`img/app_launcher_icon.bmp`）を最大60秒間、1秒間隔で探す。見つかればクリックしてアプリを起動する（`app_load_test_monitor.ahk`:271-300）。
2. 開始ボタン（`img/app_start_btn.bmp`）が既に見えている場合は、アプリ起動済みとみなして手順1をスキップする（`app_load_test_monitor.ahk`:293-298）。
3. 起動後2秒待ち、開始ボタンを最大30秒間、0.5秒間隔で探し、見つかればクリックしてテストを開始する（`app_load_test_monitor.ahk`:328-359）。
4. 60秒／30秒のいずれかで検知できなかった場合は「起動タイムアウト」として、エビデンス保存・イベント記録・Webhook通知を行い、復旧モードに応じた処理へ移る（`app_load_test_monitor.ahk`:274-289、334-349）。

## 4. 監視ループ

テスト開始後、監視スクリプトは1秒周期のメインループを回し、以下の処理をそれぞれ独立した経過時間で実行する（`app_load_test_monitor.ahk`:362-455）。

### 4.1 リソース計測（1分間隔）

- 60秒ごとにBlueStacks（`HD-Player.exe`）のメモリ使用量（MB）とCPU使用率（%）を取得し、CSVに1行追記する（`app_load_test_monitor.ahk`:369-372、899-911）。
- 監視開始直後にも `START` タグで1件記録する（`app_load_test_monitor.ahk`:366）。

### 4.2 画面スキャン（既定10秒間隔）

スキャン間隔の既定値は10,000ミリ秒（`app_load_test_monitor.ahk`:36）。各スキャンでは次を行う（`app_load_test_monitor.ahk`:405-424）。

1. 警告ダイアログの自動クローズ（4.3参照）。
2. テストログ出力の検知画像（`img/test_step_10.bmp`）があれば、DUMPトリガー画像（`img/metric_log_trigger.bmp`）をクリックしてログ出力を実行する。

なおGUIには「監視: 10分毎の定期ポーリング実行中」という固定文言が表示されるが（`app_load_test_monitor.ahk`:135-139）、実際のスキャン間隔は設定値（既定10秒）であり、表示文言とは一致しない（実装上の注記）。【2026-12-03：表示文言を「監視: 定期ポーリング実行中」に修正済み】

### 4.3 警告ダイアログの自動クローズ

- `warning_popup_close1.bmp` 〜 `warning_popup_close3.bmp` の3種の画像を順に探し、見つかればクリックして閉じ、テストを継続する。1回で閉じなければ再試行する（`app_load_test_monitor.ahk`:484-503）。
- 正常に閉じた場合はイベント `WARNING_CLOSED` を記録し、設定が有効ならWebhook通知も送る（`app_load_test_monitor.ahk`:495-500）。
- ただし、リポジトリの `img/` フォルダに同梱されているのは `warning_popup_close1.bmp` のみであり、2番・3番の画像の保存場所は利用者が把握しており、実運用環境側に配置されている（2026-12-03 本人申告）。

### 4.4 メモリ解放キーの送信（既定10秒間隔）

- 既定10,000ミリ秒間隔で（`app_load_test_monitor.ahk`:36）、エミュレータのウィンドウをアクティブにして設定キー（既定 `q`）を送信する（`app_load_test_monitor.ahk`:391-403）。
- このキーが対象アプリ側でどのような操作を意味するかはコードからは **UNKNOWN**。

### 4.5 致命的クラッシュの検知

- クラッシュ画面の画像（`img/fatal_crash_alert.bmp`）が検知された場合、異常として扱う。検知はメインループ（1秒周期）ごとに行われ、一度処理すると画面が消えるまで再処理しない（`app_load_test_monitor.ahk`:426-449）。
- 検知時の処理順序は次の通り（`app_load_test_monitor.ahk`:430-443）。
  1. その時点のリソース値を `CRASH` タグで記録する。
  2. スクリーンショットを保存する（4.6参照）。
  3. ADB Logcatを保存する（4.6参照）。
  4. イベント `CRASH` を記録する。
  5. Webhook通知を送る（有効時）。
  6. HTMLレポートを再生成する。
  7. 復旧モードに応じた復旧処理を行う（第5節参照）。
- クラッシュ画面が（手動操作などで）消えた場合は、通常監視へ自動で復帰する（`app_load_test_monitor.ahk`:445-449）。

### 4.6 エビデンスの自動保存

異常検知（クラッシュ／起動タイムアウト）のたびに、`error_logs/` フォルダへ次を保存する。

- スクリーンショット: ファイル名は `<YYYYMMDD_HHMMSS>_<種別>.png`。種別は `crash` または `launch_timeout`。撮影範囲は設定により「PC画面全体」「BlueStacksウィンドウのみ」「撮らない」の3択（`app_load_test_monitor.ahk`:712-745）。
- ADB Logcat: ファイル名は `<YYYYMMDD_HHMMSS>_<種別>_logcat.txt`。検知時刻からさかのぼって直近N分間（既定3分）のログを時刻指定で取得する（`app_load_test_monitor.ahk`:747-775）。この機能は無効化できる（`app_load_test_monitor.ahk`:749-750）。

## 5. 異常時の復旧（4段階モード）

異常検知後の復旧動作は、設定 `AutoRestartMode` の4段階で切り替える（`app_load_test_monitor.ahk`:1129-1153）。

| モード | 名称（GUI表記） | 動作 |
|---|---|---|
| 1 | 両方オン（本番耐久モード） | 監視スクリプトが終了コード10で終了し、バッチ側がエミュレータ強制終了→ディスク圧縮→両方再起動を行う |
| 2 | BlueStacksのみ再起動（AHK維持） | 監視スクリプトは終了せず、その場でエミュレータだけを強制終了・再起動し、アプリ起動からやり直す（`app_load_test_monitor.ahk`:1133-1143） |
| 3 | AHKのみ再起動（BlueStacks維持） | 終了コード11で終了し、バッチ側が監視スクリプトだけを再起動する（`app_load_test_monitor.ahk`:1144-1149） |
| 4 | 両方オフ（デモ・確認モード） | エビデンス保存・記録・通知・レポート更新まで行い、再起動はせず現状維持する（`app_load_test_monitor.ahk`:1150-1152） |

終了コード10を受けたバッチの処理: エミュレータプロセスを強制終了し（`run_load_test.bat`:74-76）、`DiskCompressTool.exe` が存在すれば `--instance <インスタンス名> --silent` でディスク圧縮を実行し（`run_load_test.bat`:78-83）、5秒待って起動ループに戻る（`run_load_test.bat`:84）。

## 6. 定時サイクル再起動（2時間）

- テスト開始から7,200,000ミリ秒（2時間）経過すると、1サイクル完走として処理する（`app_load_test_monitor.ahk`:374-388）。この機能はGUIのトグルでON/OFFできる（既定ON、`app_load_test_monitor.ahk`:35）。
- 完走時はイベント `CYCLE_COMPLETE` の記録とWebhook通知を行い、ステージ番号を1つ進めて（上限12、超えたら1に戻る）終了コード10で終了し、全再起動する（`app_load_test_monitor.ahk`:379-388）。
- ステージ番号は手動でも切り替えでき、その場合は0〜12の範囲で循環する（`app_load_test_monitor.ahk`:117-124）。

## 7. 画面暗転モードとPCシャットダウン連動

### 7.1 暗転モード

- モード1（今すぐ消灯）: ディスプレイをOFFにするメッセージを送り、省電力暗転状態を維持する。監視やキー送信で一時的に画面を起こす間は暗転を保留する（`app_load_test_monitor.ahk`:468-482、146-149）。
- モード2（常時点灯）: 暗転しない（`app_load_test_monitor.ahk`:477-481）。
- 輝度変更はWMI経由で行い、復帰時の輝度は固定値50が使われる（`app_load_test_monitor.ahk`:33、549-555）。実際の元の輝度を読み取って保存する処理はコード内に無く、復帰輝度が常に50になるかどうかは環境依存のため **UNKNOWN**。

### 7.2 PCシャットダウン連動

- GUIでシャットダウン予定日時（12桁の数字 `YYYYMMDDHHmm`）を設定できる（`app_load_test_monitor.ahk`:76-94）。10秒間隔で残り時間を監視する（`app_load_test_monitor.ahk`:262）。
- 終了7分前〜5分前かつモード1の場合、先行してモード2へ切り替え輝度を10にする（`app_load_test_monitor.ahk`:107-110）。
- 終了5分前になると安全終了シーケンスを実行し、終了コード10で終了する（`app_load_test_monitor.ahk`:111-115、457-466）。
- 設定時刻を過ぎた場合は設定が自動でクリアされる（`app_load_test_monitor.ahk`:100-106）。

## 8. 手動操作

- GUIの閉じるボタン、または Pause キー: レポートを生成して終了コード0で終了する。バッチ側は「手動停止」と判断し、エミュレータを維持したまま終了する（`app_load_test_monitor.ahk`:179-184、244 ／ `run_load_test.bat`:53-57）。
- 「今すぐ再起動」ボタン: 誤操作防止のため、表示された数字（1〜9のランダム）と同じボタンを押す認証を通過した場合のみ、終了コード10で再起動する（`app_load_test_monitor.ahk`:151-177）。
- モード1のとき PgUp+PgDn または Home+End の同時押し: モード2（常時点灯）へ切り替える（`app_load_test_monitor.ahk`:186-189）。
- 「一括監視オフ」ボタン: 監視間隔・メモリ解放を無効化し、復旧モードを4にする（設定変更用、`app_load_test_monitor.ahk`:1155-1168）。

## 9. 出力物

### 9.1 ログファイル

- `load_test_log.txt`: 状態・動作の時系列ログ（`app_load_test_monitor.ahk`:67-70）。書式は `yyyy-MM-dd HH:mm:ss - [状態] 動作`。

### 9.2 メトリクスCSV

- `reports/metrics_log.csv`: 列は `Timestamp,Stage,MemoryMB,CpuPercent,EventTag`（`app_load_test_monitor.ahk`:905）。EventTag は `START` / `NORMAL` / `CRASH` など。

### 9.3 イベントCSV

- `reports/events_log.csv`: 列は `Timestamp,Stage,EventType,Detail,ScreenshotFile,LogcatFile`（`app_load_test_monitor.ahk`:919）。EventType は `CRASH` / `WARNING_CLOSED` / `LAUNCH_TIMEOUT` / `CYCLE_COMPLETE`。

### 9.4 HTMLレポート

- `reports/test_report.html` を生成する（`app_load_test_monitor.ahk`:930-1010）。内容は次の通り。
  - サマリーカード: 総テスト稼働時間、完走サイクル数、クラッシュ検知件数、警告ポップアップ処理件数。
  - Chart.jsによる2軸折れ線グラフ（左軸メモリMB、右軸CPU% 0〜100）。Chart.jsはCDN（cdn.jsdelivr.net）から読み込む（`app_load_test_monitor.ahk`:972）。
  - イベント一覧表（最新順）。Logcatファイルがある行には、重要エラーの抜粋を折りたたみ表示する。抜粋対象は `FATAL EXCEPTION` / `OutOfMemoryError` / `ANR in` / `E/AndroidRuntime` を含む行で、ヒット箇所から6行分を最大3件まで取り出す（`app_load_test_monitor.ahk`:1012-1039）。
- レポートは異常検知時・サイクル完走時・手動停止時などに自動再生成され、GUIボタンからはブラウザ表示まで行う（`app_load_test_monitor.ahk`:256）。
- 総稼働時間はセッションごとにINIの `[Stats] TotalElapsedSec` へ累積される（`app_load_test_monitor.ahk`:875-884）。

### 9.5 記録のリセットとアーカイブ

- 「テスト記録を新規リセット」では、既存のCSV・HTMLを `reports/archive_YYYYMMDD_HHMMSS/` へ移動してから新規計測を始める（`app_load_test_monitor.ahk`:1095-1127）。

### 9.6 エラー起点ログ抽出（手動機能）

- 詳細設定から開くGUIで、現在のLogcatからエラー行（正規表現で `F/` または `E/` 始まり、もしくは `FATAL EXCEPTION` / `OutOfMemoryError` / `ANR in` を含む行）を抽出し、最新15件を新しい順に提示する（`app_load_test_monitor.ahk`:777-846、特に808、819-827）。
- エラーを選び、前後1分／3分／5分／10分（既定は前後3分）の範囲を指定すると、その時間帯のログだけを `error_logs/extracted_*.txt` に切り出して開く（`app_load_test_monitor.ahk`:835-837、848-870）。

## 10. 外部通知（Discord / Slack Webhook）

- 有効化されURLが設定されている場合、次のイベントで通知を送る（`app_load_test_monitor.ahk`:1057-1078）。
  - `CRASH`（クラッシュ検知）、`LAUNCH_TIMEOUT`（起動タイムアウト）、`CYCLE_COMPLETE`（サイクル完走）、`WARNING_CLOSED`（警告自動クローズ。ただし専用の有効フラグがONのときだけ、`app_load_test_monitor.ahk`:498-499）。
- 通知文には発生日時、現在ステージ（Stage N / 12）、内容、保存したエビデンスのファイル名が含まれる（`app_load_test_monitor.ahk`:1070-1074）。
- 詳細設定タブからテスト送信ができる（`app_load_test_monitor.ahk`:1044-1055）。

## 11. デモ体験モード

- エミュレータ環境がないPCでも、詳細設定の「デモ体験」ボタンから疑似データを生成して一連の流れを体験できる（`app_load_test_monitor.ahk`:1170-1201）。
- 疑似メトリクスはメモリ 185.4MB → 248.9MB → 312.6MB（CRASH）→ 190.2MB（START）の4点で、警告クローズとクラッシュの疑似イベントを記録し、Webhook送信（有効時）とHTMLレポートのブラウザ表示まで行う（`app_load_test_monitor.ahk`:1180-1197）。

---

# 第2部 実装仕様

## 12. ファイル構成

| ファイル | 役割 |
|---|---|
| `run_load_test.bat`（84行） | プロセス管理層。管理者昇格、エミュレータ起動、監視スクリプトの同期実行と終了コード分岐、終了コード10時の強制終了とディスク圧縮（`run_load_test.bat`:41-84） |
| `app_load_test_monitor.ahk`（1,252行） | 監視・制御・レポート・通知の本体。AutoHotkey v2.0必須（`app_load_test_monitor.ahk`:1） |
| `mode_config.ini`（実ファイルは非公開） | 実行時設定。`.gitignore` で除外され、リポジトリには `mode_config.example.ini` のみ同梱（`.gitignore`:1-2） |
| `mode_config.example.ini`（26行、UTF-16LE） | 設定サンプル（第14節参照） |
| `img/*.bmp` | 画像認識用テンプレート。同梱は `app_launcher_icon.bmp`、`app_start_btn.bmp`、`fatal_crash_alert.bmp`、`metric_log_trigger.bmp`、`test_step_10.bmp`、`warning_popup_close1.bmp` の6点 |
| `error_logs/`（自動生成） | スクリーンショットとLogcatの保存先（`.gitignore`:5-7） |
| `reports/`（自動生成） | メトリクスCSV、イベントCSV、HTMLレポート、アーカイブの保存先（`.gitignore`:5-7） |
| `load_test_log.txt`（自動生成） | テキストログ（`app_load_test_monitor.ahk`:30） |

実行時に使う主なパスはスクリプト冒頭のグローバル変数で定義される（`app_load_test_monitor.ahk`:28-42）。

## 13. 終了コード設計

監視スクリプト（AHK）からバッチへの制御は終了コードで行う。

| コード | AHK側の発生箇所 | バッチ側の処理 |
|---|---|---|
| 0 | GUIを閉じる／Pauseキー（`app_load_test_monitor.ahk`:184、244） | 手動停止として終了。エミュレータは維持（`run_load_test.bat`:53-57） |
| 10 | 安全終了シーケンス（`app_load_test_monitor.ahk`:457-466）、2時間サイクル完走（:388）、手動再起動の認証通過（:177） | エミュレータ強制終了→ディスク圧縮→全体を再起動（`run_load_test.bat`:74-84） |
| 11 | 復旧モード3のとき（`app_load_test_monitor.ahk`:1144-1149） | 2秒待ってAHKのみ再実行（`run_load_test.bat`:60-64） |
| 上記以外 | （異常終了） | 異常停止として `pause` して終了。エミュレータは維持（`run_load_test.bat`:67-71） |

## 14. 設定（mode_config.ini）

### 14.1 AHKが読み書きするキー

`InitializeMacro` で読み込むキーと既定値（`app_load_test_monitor.ahk`:207-228）。

| セクション | キー | 既定値 | 備考 |
|---|---|---|---|
| Settings | Mode | 2 | 1=消灯、2=常時点灯 |
| Settings | StageCount | 1 | 現在のステージ番号 |
| Settings | ShutdownTime | （空） | 12桁日時。期限切れは自動クリア（:231-232） |
| Settings | MonitorInterval | 10000 | ミリ秒。0で監視無効 |
| Settings | MemClearInterval | 10000 | ミリ秒。0以下ならメモリ解放無効化（:229-230） |
| Settings | MemClearKey | q | 送信キー |
| Settings | SSCaptureMode | 1 | 1=画面全体、2=BSウィンドウのみ、3=撮らない |
| Settings | AdbLogEnabled | 1 | |
| Settings | AdbLogMinutes | 3 | Logcatのさかのぼり分数 |
| Settings | AutoRestartMode | 1 | 復旧モード1〜4 |
| Paths | InstanceName | Pie64 | |
| Paths | BlueStacksPath | C:\Program Files\BlueStacks_nxt | |
| Paths | AdbPath | C:\Program Files\BlueStacks_nxt\HD-Adb.exe | |
| Paths | AdbPort | 127.0.0.1:5555 | |
| Paths | TargetExe | ahk_exe HD-Player.exe | 監視対象ウィンドウ指定 |
| Webhook | Enabled | 0 | |
| Webhook | Url | （空） | 読み込み時に前後の空白と引用符を除去（:227） |
| Webhook | NotifyWarning | 0 | 警告クローズ時も通知するか |
| Stats | TotalElapsedSec | 0 | 総稼働秒数の累積（:875-884） |

詳細設定GUIから保存されるキー範囲は `SaveDetailSettings` に定義される（`app_load_test_monitor.ahk`:677-690）。詳細設定で選べる選択肢は次の通り。

- スキャン間隔: 1秒／3秒／5秒／10秒／無効（`app_load_test_monitor.ahk`:570-571）
- メモリ解放間隔: 10秒／30秒／1分／5分／無効（`app_load_test_monitor.ahk`:591-592）
- Logcat取得範囲: 直近1分／3分／5分／10分／30分（`app_load_test_monitor.ahk`:621-622）
- スクショ範囲: PC画面全体／BlueStacksウィンドウのみ／撮らない（`app_load_test_monitor.ahk`:610-612）

### 14.2 バッチが読むキー

バッチはINI全体を1行ずつ走査し、`InstanceName` / `AhkPath` / `BlueStacksPath` の3キーをセクション無関係に取り込む（`run_load_test.bat`:26-34）。INIが無い場合の既定値は、インスタンス名 `Pie64`、AHK実行ファイル `C:\Program Files\AutoHotkey\v2\AutoHotkey.exe`、BlueStacksパス `C:\Program Files\BlueStacks_nxt`（`run_load_test.bat`:20-23）。

### 14.3 サンプルINI（mode_config.example.ini）の値

サンプルの値はコード既定値とは異なる点がある（`mode_config.example.ini`:1-26）。

- `MonitorInterval=0`、`MemClearInterval=0`（いずれも無効の設定で収録）
- `AutoRestartMode=4`（デモ・確認モード）
- `[Stats] TotalElapsedSec=155`（実測の残存値とみられる）
- `[Webhook] Enabled=1`、`Url=""`（空）
- `AutoRestartOnError=0` というキーが11行目に存在するが、このキーを読み書きする箇所はAHKコード内に存在しない。その役割は **UNKNOWN**（未使用の旧キーと推定されるが、コードからは断定できない）。【2026-12-03：サンプルINIから当該キーを削除済み】

実運用で使われた `mode_config.ini` 本体の設定値は非公開のため **UNKNOWN**。

## 15. 画像認識の実装

- 検知・クリックともに対象ウィンドウ（`ahk_exe HD-Player.exe`）の矩形を取得し、四辺に20ピクセルの余白を付けた範囲で `ImageSearch` を行う。ウィンドウが存在しない、または最小化されている場合は検知失敗として扱う（`app_load_test_monitor.ahk`:505-547）。
- 色の許容誤差は通常 `*45`。ただし `metric_log_trigger.bmp` のみ `*135` に加えて黒色（0x000000）を透過色とする指定を使う（`app_load_test_monitor.ahk`:515、533）。
- クリック位置は、通常は検知位置から (+45, +25)、DUMPトリガーのみ (+15, +12) のオフセット。クリック後は元のマウス位置へ戻す（`app_load_test_monitor.ahk`:538-544）。

## 16. 外部コマンド・APIの使い方

### 16.1 ADB（HD-Adb.exe）

- Logcat取得時は、まず `HD-Adb.exe connect <AdbPort>` を実行し、続けて `HD-Adb.exe -s <AdbPort> logcat -d -v time -T "<MM-DD HH:mm:ss.000>"` を実行してファイルへリダイレクトする。開始時刻は現在時刻から `AdbLogMinutes` 分を引いて算出する（`app_load_test_monitor.ahk`:765-771）。
- エラー起点抽出用の一括取得では `-T` を付けずに全量ダンプする（`app_load_test_monitor.ahk`:793-795）。
- いずれも `cmd /c` 経由・非表示で実行する（`app_load_test_monitor.ahk`:770、795）。

### 16.2 WMI

- メモリ使用量: `Win32_Process` から `Name='HD-Player.exe'` の `WorkingSetSize` を合算し、MB（1,048,576で除算、小数1桁）に換算（`app_load_test_monitor.ahk`:886-892）。
- CPU使用率: `Win32_PerfFormattedData_PerfProc_Process` から `Name LIKE 'HD-Player%'` の `PercentProcessorTime` を合算し、環境変数 `NUMBER_OF_PROCESSORS` で割って小数1桁に丸める（`app_load_test_monitor.ahk`:893-896）。
- 輝度変更: `root\WMI` の `WmiMonitorBrightnessMethods.WmiSetBrightness(0, level)` を呼ぶ（`app_load_test_monitor.ahk`:549-555）。
- 画面OFF/ONはAPI呼び出しではなく、`SendMessage(0x112, 0xF170, ...)`（SC_MONITORPOWER、2=OFF／-1=ON）を "Program Manager" 宛に送る方式である（`app_load_test_monitor.ahk`:148ほか）。

### 16.3 スクリーンショット

PowerShellを非表示で起動し、`System.Drawing` の `CopyFromScreen` でキャプチャしてPNG保存する（`app_load_test_monitor.ahk`:730-739）。

### 16.4 Webhook送信

- COMオブジェクト `WinHttp.WinHttpRequest.5.1` でJSONをPOSTする。URLに `slack.com` を含めば本文キーは `text`、それ以外は `content`（Discord形式）と自動判別する（`app_load_test_monitor.ahk`:1080-1093）。
- 成功判定はHTTPステータスが200以上300未満（`app_load_test_monitor.ahk`:1092-1093）。本文のエスケープは簡易的な置換のみで実装されている（`app_load_test_monitor.ahk`:1082-1085）。

### 16.5 プロセス操作

- エミュレータ強制終了: `taskkill /f /t /im HD-Player.exe`（`app_load_test_monitor.ahk`:1137 ／ `run_load_test.bat`:75）。
- エミュレータ起動: `HD-Player.exe --instance <InstanceName>`（`app_load_test_monitor.ahk`:1139 ／ `run_load_test.bat`:43）。
- ディスク圧縮: `DiskCompressTool.exe --instance <InstanceName> --silent`（`run_load_test.bat`:80）。ファイルが存在しない場合は圧縮をスキップして再起動する（`run_load_test.bat`:81-83）。
- バッチ起動時には既存の `AutoHotkey.exe` / `AutoHotkey64.exe` を強制終了する（`run_load_test.bat`:38-39）。

## 17. タイマー構成

| 周期 | 処理 | 出典 |
|---|---|---|
| 5,000ミリ秒 | `MonitorSystemWake`（モード1で暗転維持の再送） | `app_load_test_monitor.ahk`:262 |
| 10,000ミリ秒 | `CheckShutdownTimer`（シャットダウン連動の判定） | `app_load_test_monitor.ahk`:262 |
| 1,000ミリ秒（ループ） | メインループ本体。内部で60秒計測、設定間隔のスキャン／キー送信、2時間判定、クラッシュ画像チェックを行う | `app_load_test_monitor.ahk`:367-453 |
| ワンショット | 起動直後に `MainWorkflow` を開始 | `app_load_test_monitor.ahk`:262 |

## 18. 動作環境（README記載とコードの対応）

- OS: Windows 10 / 11、ランタイム: AutoHotkey v2.0、対象エミュレータ: BlueStacks 5（ADB接続有効化済み）とする（`README.md`:137-141）。コード側でBlueStacksのバージョンを判定する処理は無く、対象バージョンのコード上の根拠は **UNKNOWN**（READMEの記載のみ）。
- 管理者権限が事実上必須である（バッチ・AHK双方が自動昇格する、`run_load_test.bat`:6-11 ／ `app_load_test_monitor.ahk`:7-19）。

## 19. UNKNOWN項目の一覧

コードを精読しても確定できなかった事項は次の通り。

1. テスト対象アプリの名称・パッケージ名（画像認識のみで識別しており、コード内に記載なし。対象がBlueStacks上の自作アプリであることは2026-12-03に本人申告で判明したが、名称・パッケージ名は未提示）。
2. ~~`warning_popup_close2.bmp` / `warning_popup_close3.bmp` の実在~~【解消：保存場所は本人が把握しており、実運用環境側に配置されている（2026-12-03 本人申告）】
3. INIキー `AutoRestartOnError` の役割（サンプルINIに存在したが、AHKコード内に読み書き箇所なし。2026-12-03にサンプルINIから削除済み）。
4. 実運用時の `mode_config.ini` の設定値（本体は非公開で、サンプル値のみ確認可能）。
5. メモリ解放キー（既定 `q`）が対象アプリ側で果たす具体的な操作。
6. `test_step_10.bmp` が表す具体的な画面状態（コード上の文言からは「テストログ出力の検知」とまでしか分からない）。
7. 輝度復帰値50が、利用者の元の輝度設定と一致するか（元の輝度を取得する処理がコード内に無い）。
8. BlueStacksの対象バージョン（「BlueStacks 5」はREADME記載のみで、コードに判定処理なし）。

---

以上。
