# サイバーセキュリティ・ポートフォリオ

**個人開発・技術研究 · [junya17](https://github.com/junya17)**

[English](README.md)

ネットワーク観測、デジタルフォレンジック、画像プライバシー、OS内部解析、Web認証・認可、ローカルAI分析を題材に、セキュリティ技術を研究・実装しています。観測可能な事実、再現できる実験、明示したセキュリティ上の制約を重視しています。

> 個人の研究・学習プロジェクトであり、本番用として認証された製品ではありません。テスト結果は各リポジトリに記録された開発時の結果で、第三者監査ではありません。

## 主要プロジェクト

| プロジェクト | 研究・開発領域 | 状態（2026-12-28） |
|---|---|---|
| [JUN AI Security Box](https://github.com/junya17/jun-security-box) | ネットワーク監視・署名・AI | [v0.3.0 リリース](https://github.com/junya17/jun-security-box/releases/tag/v0.3.0) |
| [JUN Image Inspector](https://github.com/junya17/jun-image-inspector) | 画像プライバシー・来歴検証 | v1.1.0 |
| [JUN Memory Lab](https://github.com/junya17/jun-memory-lab) | ARM64・仮想メモリ・プロセス解析 | main v0.4.1（README記載） |
| [JUN WiFi Lab](https://github.com/junya17/jun-wifi-lab) | 無線ネットワーク観測 | v0.5.0 |
| [JUN RAW Forensics](https://github.com/junya17/jun-raw-forensics) | RAW画像フォレンジック | v0.1.0 |
| [JUN Auth Lab](https://github.com/junya17/jun-auth-lab) | 認証・認可・Webセキュリティ | main v0.1.0（README記載） |

状態・バージョンは参照日時点の公開リリースまたはREADMEを根拠に掲載し、mainのバージョン表記とタグ付きリリース、商用導入を区別しています。

## 1. JUN AI Security Box

[ソース・構成・検証](https://github.com/junya17/jun-security-box) · [CI記録](https://github.com/junya17/jun-security-box/actions/runs/51006853147)

- **目的：** 所有または監視許可のあるネットワーク上のARP近隣情報の異常を調査する。
- **技術：** Python、FastAPI、SQLite、Ed25519、SHA-256、Ollama/Qwen、Docker Compose、GitHub Actions。
- **機能：** 署名付き信頼設定、公開鍵フィンガープリント検証、ルール検知、再起動後も継続するイベント管理・重複抑制、ハートビート、ヘルスチェック、架空データによる隔離デモ。AIは調査の補助に限定し、端末登録や遮断の権限を付与しない。
- **価値：** 設定の改変検知、ログに基づく調査、AIと決定権限の分離。
- **検証：** README記載の19テストスクリプト成功、Python 3.11/3.12・Docker CI成功、合成データで改変拒否・復旧等を確認。
- **改善余地：** ARPは偽装可能で、異常は攻撃の証明ではない。認証のないダッシュボードは外部公開しない。実LANでの長期検証、独立監査、イベント相関、保存期間、誤検知評価を改善する。

## 2. JUN Image Inspector

[ソース・検証](https://github.com/junya17/jun-image-inspector)

- **目的：** JPEGの公開前に個人情報や来歴を調べ、原本を保護する。
- **技術：** Python、FastAPI、ExifTool、c2patool、JPEG/JUMBF/MPF構造解析、SHA-256、画素・ICC整合性比較。
- **機能：** EXIF/XMP/IPTC/GPS検査、選択的削除、C2PA署名と証明書信頼性の区別、バイナリ比較、対応HDR Gain Map情報の解析、原本保護、入力検証、C2PA／MPFのfail-closed保護。
- **価値：** EXIF以外に残る情報の調査、来歴の保護とプライバシーの両立。
- **検証：** v1.1.0 README記載の回帰17/17、HDR API入力4/4、JPEGクリーニング回帰6/6、原本整合性・改変保護検査。初期Gitleaks・pip-auditは対象の検出なし、Bandit High/Medium各0、Low 8件。
- **改善余地：** JPEG限定、形式・HDR解析の範囲に制約あり。C2PAの欠如はAI未使用を意味せず、署名有効でも画像の真実性は保証しない。不正形式のテスト、デコード隔離、プライバシーレポートを強化する。

## 3. JUN Memory Lab

[ソース](https://github.com/junya17/jun-memory-lab) · [macOS実機研究レポート（2026-12-27）](https://github.com/junya17/jun-memory-lab/blob/main/docs/rss-growth-experiment.md)

- **目的：** ARM64、仮想メモリ、プロセス分離、防御機構をシミュレーションとmacOSの読み取り専用実測につなげる。
- **技術：** JavaScript ES Modules、HTML/CSS、Python、SQLite、シェル、Node.jsテスト、vm_stat/sysctl/memory_pressure、vmmap。
- **機能：** 命令実行、MMU/TLB、ページ権限、スタック・ヒープ、NX/ASLR/PAC概念モデル、集約メモリ統計とスナップショット比較。PID別RSS/VSZ、プロセス識別・再起動・欠測を考慮した時系列と増加判定。
- **ローカル監視：** 明示的な開始操作で5秒間隔の収集、ローカルSQLiteの有界履歴、アプリ内通知。手動vmmap解析は現在権限と最大権限を区別し、表示結果から生のアドレス・パスを除外する。
- **価値：** OSの権限境界を理解し、測定値と仮説に基づいてプロセスを調査する。

**実験結果（v0.4.1、2026年12月27日）：**

| 実験 | 記録された観察結果 |
|---|---|
| 制御されたメモリ増加 | Pythonで32 MiB×6回、最大192 MiBの追加データを保持。開発者のMacで1回、RSSの継続増加通知（+129.2 MiB）を確認。 |
| 手動収集・vmmap取り込み | 別の実機1回の観察で12スナップショットを取り込み、13,294領域行を認識。領域種別と現在／最大権限の集計表示を確認。 |

**改善余地：** 実機画面による観察であり、生データとの独立照合は未実施。RSS通知値は観測区間の変化で、最大値・総確保量ではない。vmmapの領域行数は物理ページ数ではない。リーク・攻撃検知精度を証明したものではない。正常系を含む反復実験、権限制約、パーサー精度・他環境での再現性を検証する。

## 4. JUN WiFi Lab

[ソース・計算モデル](https://github.com/junya17/jun-wifi-lab)

- **目的：** 無線接続の信号・チャネル・時間変化を計測し、原因調査を支援する。
- **技術：** Python、CoreWLAN、FastAPI、SQLite、pytest、JavaScript。
- **機能：** RSSI/ノイズ/SNR、周辺チャネル・帯域重複推定、遅延・損失・速度計測、30秒間隔の観測履歴、ルールベースの異常イベント、時系列グラフ。スキャン結果にSSID/BSSIDを保存しない設計。
- **価値：** 通信環境のベースライン把握、信号の異常と障害の切り分け。
- **検証：** 計算・チャネル重複・推薦・スナップショット・モックAPIテスト、macOS CIの記載あり。
- **改善余地：** 推定重複電力は実測干渉やエアタイムではない。検知結果だけで攻撃や原因を確定しない。再現性のある測定とセキュリティ診断を発展させる。

## 5. JUN RAW Forensics

[ソース・解析モジュール](https://github.com/junya17/jun-raw-forensics)

- **目的：** 書き換え可能なメタデータとは別に、RAWのセンサーデータの物理・統計的特性を研究する。
- **技術：** Python、統計・信号処理、FFT、SHA-256、CLI、JSON。
- **機能：** センサー統計・ヒストグラム・エントロピー、Bayer配列、量子化、ノイズ、空間相関、周波数・残差解析、JSONレポート。原本のハッシュ検証、読み取り専用配列、上書き防止、分析モジュール障害の分離。
- **価値：** 画像フォレンジックの研究と証拠保全、再現性。
- **検証：** READMEに71件の自動テストと成功バッジを記載。
- **改善余地：** 真正・改変・AI生成の自動分類器ではない。統計的異常は改変の証明にならない。カメラ別参照データ、科学的な評価、不明なRAWを扱うデコーダの隔離を進める。

## 6. JUN Auth Lab

[ソース](https://github.com/junya17/jun-auth-lab) · [テスト報告（2026-12-27）](https://github.com/junya17/jun-auth-lab/blob/main/TEST_REPORT.md)

- **目的：** 架空アカウントだけを使ったローカル実験で、認証（誰か）と認可（何を許可するか）の境界を理解する。
- **技術：** Python、FastAPI、Argon2id、HMAC-SHA-256、PyJWT、cryptography（ECDSA P-256）、JavaScript、unittest。
- **機能：** ランダムソルト付きパスワードハッシュ、HMAC、JWTの署名・期限・issuer/audience検証。HttpOnly/SameSite Cookie、セッション失効・ログアウト、独立した更新トークンのローテーション・再利用検出モデル。所有者チェック（BOLA対策）、CSRFのHost/Origin/トークン検証、Origin/CORS、textContentとCSPによるXSS防御。公開鍵チャレンジの一度限りの利用・再送拒否、任意のWebAuthn実験（実機未検証）。
- **価値：** ログイン済みでも他人のデータは取得できない、という権限境界をHTTP応答で観察できる。
- **検証：** Linux/Python 3.12.16でunittest 42件成功、JavaScript構文確認、実ループバックHTTP APIのセッション・認可・CSRF・ログアウト等をテスト済み（プロジェクト報告）。架空ユーザーの自分の情報は200、他人の情報は403、ログアウト後は401となる例を文書化。
- **改善余地：** 独立した実験群であり、本番用の統合認証基盤ではない。macOS実機ブラウザ、WebAuthn/Touch ID・パスキー登録と認証、依存関係の脆弱性監査・第三者レビューは未検証。OAuth/OIDCは未実装。

## 画像メタデータのプライバシー研究

Lightroomで異なる経路から書き出した画像のメタデータログを比較した探索的研究では、EXIFの一部撮影情報がなくても、XMP/IPTCに情報が残るケースを観察しました。C2PA関連情報は片方のログにはあり、もう片方では出力に見当たりませんでした。

これはログレベルの観察で、画像本体やC2PA署名の独立検証、SNSの判定ロジックの因果解明ではありません。書き出し条件や解像度が異なるため、今後は同じ元画像・編集・画質の対照実験を行います。

EXIFだけでなくXMP、IPTC、埋め込みサムネイル、文書IDなども確認し、原本を保存した上で公開用コピーの個人情報を最小化します。来歴やAI編集の表示は誠実に扱います。

## OS関連の補足プロジェクト

| リポジトリ | 内容・制約 |
|---|---|
| [Inside My Computer](https://github.com/junya17/inside-my-computer) | C/libproc、Python/FastAPI、CanvasによるmacOSスレッドCPU・状態観測。初期試作でサンプリングと権限制約あり。 |
| [MINI EDR for macOS](https://github.com/junya17/mini-edr-macos) | Pythonによるプロセス起動・終了、PID/PPID等の観測。学習用で脅威検知・遮断は未実装。 |
| [JUNYA System Monitor](https://github.com/junya17/junya-system-monitor) | psutil/rich、vm_statによる資源監視。v0.5。資源指標だけでセキュリティ異常は断定できない。 |

## 実践した技術

| 領域 | 作品・技術 |
|---|---|
| バックエンド | Python、FastAPI、REST API、SQLite |
| 暗号・信頼境界 | Ed25519、SHA-256、公開鍵フィンガープリント、C2PA、Argon2id、HMAC、ECDSA |
| Web認証・認可 | Auth Lab：Cookie・セッション、JWT検証、所有者チェック、CSRF/XSS防御 |
| セキュリティ観測 | ARP、RSSI/SNR、イベント永続化、時系列・異常検知 |
| OS・低レイヤ | ARM64、MMU/TLB、RSS時系列、vmmap権限、C/libproc |
| 実験・観測 | macOSでの制御されたメモリ増加、RSS変化の観察、別個のvmmap取り込み確認、Auth LabのローカルHTTPテスト |
| フォレンジック | JPEG構造・メタデータ、RAW統計、原本保全 |
| AI開発 | ローカルLLMとルールベース判定の分離 |
| 開発・検証 | Git/GitHub、PR、Docker、CI、自動テスト、再現手順 |

## 今後のロードマップ

- Memory Labの実機RSS実験を正常系と比較して反復し、vmmap集計値・権限を元出力と独立照合する。
- Auth LabのmacOS実機ブラウザ・任意のWebAuthn検証、依存関係監査。
- Security Boxのデモ再現性、イベント相関、保管期間、誤検知評価。
- Image Inspectorの異常入力・来歴検証、匿名化した研究サンプルの追加。
- WiFi Labの測定条件付きデータとRAW Forensicsの参照データ・対照実験の充実。
- 日英ドキュメント、構成図、再現手順の改善。

## 利用範囲と実績の区別

監視は所有または許可されたシステム・ネットワークに限定します。公開するログ・レポートに秘密情報や識別可能なネットワーク情報・非公開画像を載せないでください。

本番導入、第三者監査、実際の攻撃阻止、脆弱性報告、商用利用者数などを実績として主張していません。各アプリの検証内容・制約はリンク先を参照してください。2026年12月28日時点の公開資料に基づくポートフォリオです。

[GitHub Profile](https://github.com/junya17)
